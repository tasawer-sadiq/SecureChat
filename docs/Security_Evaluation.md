# Security Evaluation: Baseline and Hardened

## 1. Purpose

This document tests the baseline Secure Chat build against attacks, then tests the hardened build against the same attacks. It records which attacks succeed, why they succeed, and what the hardening changed.

## 2. Test Environment

| Item | Baseline | Hardened |
|---|---|---|
| Source | Baseline.zip | hardened.zip (folder `SecureChat_Hardened`) |
| Key exchange | Unsigned Diffie-Hellman, 2048-bit | Signed Diffie-Hellman (RSA-PSS), 3072-bit |
| Encryption | AES-256-CBC, SHA-256 key | AES-256-GCM, HKDF-SHA256 key |
| Password storage | Salted SHA-256 | Argon2id |

Machines: Kali Linux with Hashcat v7.1.2 (CPU backend, PoCL) on an Intel Core i7-10610U, and a Linux sandbox used for the automated tests. All testing was done on lab machines or loopback. No other systems were targeted.

## 3. Summary of Results

| No. | Attack | Baseline | Hardened |
|---|---|---|---|
| A1 | Passive capture of the key exchange | Succeeded. Public DH values readable in Wireshark. | Public values still visible, but the signature check protects against substitution. |
| A2 | Man-in-the-middle (MITM) through a proxy that swaps the server's DH value | **Succeeded.** The proxy read the password `Sunshine42` and the chat text. The client showed no error. | **Blocked.** The client refused: "Handshake signature check failed." Nothing readable was captured. |
| A3 | Offline cracking of a password hash (dictionary, top 1,000 of rockyou) | **Succeeded.** alice's password `12345678` recovered in about 2 seconds. | Not yet measured on this build. See Section 7. |
| A4 | Tampering with an encrypted message | Not tested on the baseline. CBC does not detect changes. | Detected. Decryption fails (unit test). |
| A5 | Browser page accepting a fake bridge | Not applicable. The baseline had no pinned key. | Refused. The page showed "Could not verify the server." (browser test). |
| A6 | ARP spoofing MITM across real VMs | Not yet run on separate machines. | Not yet run on separate machines. |
| A7 | John the Ripper | Not completed. Format configuration did not load. | Not run. |

## 4. Baseline Results

### 4.1 Passive Capture (A1)

Wireshark on the loopback interface captured the browser handshake (`POST /api/handshake`). The JSON body shows the client's DH value, and the response shows the server's DH value (Figure 1). The public values are not secret, but the baseline has no way to check who sent them.

### 4.2 Offline Cracking (A3)

**Method:**
1. The stored hash is 64 hex characters (SHA-256). The salt is 32 hex characters (16 bytes), stored in the same file (Figure 2).
2. The salt was written as plain hex and passed to Hashcat with `--hex-salt` (Figure 3). Hashcat mode 1420 is SHA-256 with the salt in front of the password.
3. A dictionary attack ran on the first 1,000 entries of `rockyou.txt`.

**Result:** `12345678` recovered, with `Recovered: 1/1` and `Status: Cracked` (Figure 4).

The earlier attempts with `$HEX[...]` salts did not match because Hashcat read the salt wrongly in that format. A plain unsalted SHA-256 test confirmed Hashcat works.

### 4.3 MITM Through a Proxy (A2)

The lab proxy (`tools/mitm_lab.py` in the hardened folder, mode `baseline`) sat between the client and the baseline server. It completed a DH exchange with each side and relayed traffic. The capture recorded:

```
client->server  {"action": "register", "username": "alice", "password": "Sunshine42"}
client->server  {"type": "chat", "message": "hi bob"}
```

The client printed "Diffie-Hellman key exchange completed" and carried on normally. The victim had no warning.

## 5. Hardened Results

### 5.1 Automated Tests

Command: `python -m unittest tests.test_hardened -v`

| Result | Count |
|---|---|
| Tests run | 11 |
| Passed | 11 |

The tests cover the signed key exchange, tampered DH values, wrong signatures, out-of-range and out-of-subgroup values, GCM tamper detection, Argon2id login, legacy account upgrade, real server chat, wrong password, and MITM refusal.

### 5.2 Browser Test

Command: `python tests/browser_check.py .` (Chromium through Playwright)

| Check | Result |
|---|---|
| Two users registered through the signed handshake | Pass |
| Message from alice shown to bob | Pass |
| Sender ticks shown | Pass |
| Page errors | None |
| Bridge with a non-matching pinned key | Refused. Message: "Could not verify the server. The connection was refused." |

### 5.3 MITM Proxy Against the Hardened Build (A2)

Same proxy, mode `hardened`. The client printed:

```
Connection refused: Handshake signature check failed. Possible man-in-the-middle.
```

The capture file contained only the relay status line. The password `Sunshine42` did not appear in the capture.

### 5.4 Password Hash Cost

Measured in Python on one CPU core in the sandbox (not Hashcat, so use it for ratio only):

| Hash | Guesses per second | Time per guess |
|---|---|---|
| SHA-256 (salted, as in baseline) | about 2,160,000 | about 0.46 microseconds |
| Argon2id, time 3, memory 64 MiB, parallelism 2 | about 10.8 | about 93 milliseconds |

Argon2id is about 200,000 times slower per guess than the baseline hash in this test. The Hashcat figure for the baseline on the lab machine was 478.5 kH/s, so the same attack on Argon2id would be very much slower.

## 6. Why the Attacks Succeed or Fail

| Attack | Baseline reason | Hardened reason |
|---|---|---|
| MITM | The DH values are not signed, so the proxy can substitute its own. | The server's signature covers both DH values. The proxy cannot create a valid signature without the server's private key. |
| Offline cracking | SHA-256 is fast, the salt is stored in the same file, and the password is in the top 1,000 entries. | Argon2id is memory-hard, so each guess is very slow. The salt is still stored, but it does not make guessing faster. |
| Message tampering | CBC has no integrity check. | GCM tag rejects any change. |

## 7. Remaining Work (run in your lab)

These steps need your own VMs or a GPU. They were not completed in this sandbox.

### 7.1 Offline cracking of the hardened hash

1. Register a test account on the hardened build with a known password, for example `Sunshine42`. Copy its line from `credentials.txt`.
2. Find Hashcat's Argon2 mode number on your version:

   ```
   hashcat --help | grep -i argon
   ```

3. Benchmark the hardened hash:

   ```
   hashcat -b -m <argon2_mode>
   ```

4. Run a dictionary attack on the test account only:

   ```
   hashcat -m <argon2_mode> hardened_hash.txt short.txt
   ```

   Record the speed, the time, and whether the password was found. Expect a much lower speed than the baseline's 478.5 kH/s.

### 7.2 ARP spoofing MITM on separate VMs

1. Use three VMs on one internal network: client, server, and attacker.
2. On the attacker:

   ```
   sudo sysctl -w net.ipv4.ip_forward=1
   sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j REDIRECT --to-port 8091
   python tools/mitm_lab.py --project <baseline or hardened folder> --mode <baseline|hardened> --listen-port 8091 --log capture_<build>.jsonl
   sudo arpspoof -i eth0 -t <client_ip> <server_ip>
   sudo arpspoof -i eth0 -t <server_ip> <client_ip>
   ```

3. Capture the traffic in Wireshark on the attacker (filter `tcp.port == 8080`).
4. Run the same test on both builds and save the capture and the client's output.

Expected results: the baseline shows the password in `capture_baseline.jsonl`. The hardened build shows the signature refusal and no password in `capture_hardened.jsonl`.

### 7.3 John the Ripper

The earlier configuration did not load. Either fix it or record it as not completed.

## 8. Limitations of This Evaluation

- Only test accounts were used. Real credentials from earlier runs were not used on the hardened build.
- The sandbox measurements are from Python, not Hashcat. Use them to compare the two hashes only.
- The MITM proxy tests ran on loopback, not across a network. Section 7.2 covers the network case.
- The hardened build still lets the server read messages, and has no session tokens or replay counter (see the hardened README).

## 9. Commands Reference

| Task | Command |
|---|---|
| Install | `pip install -r requirements.txt` |
| Create keys | `python gen_keys.py` |
| Run server | `python server.py` |
| Run terminal client | `python client.py` |
| Run web client | `python client_ui.py`, then open `http://127.0.0.1:8000` |
| Unit and integration tests | `python -m unittest tests.test_hardened -v` |
| Browser test | `python tests/browser_check.py .` |
| MITM lab proxy | `python tools/mitm_lab.py --project <folder> --mode <baseline\|hardened> --listen-port 8091 --log capture.jsonl` |

## 10. Figures (Baseline Evidence)

| Figure | File | Shows |
|---|---|---|
| 1 | `../screenshots/phase_d/baseline/D1_wireshark_baseline_handshake.png` | Wireshark follow-stream of `POST /api/handshake`, with the readable DH values |
| 2 | `../screenshots/phase_d/baseline/D2_hashid_identifies_sha256.png` | `hashid` output for the stored hash |
| 3 | `../screenshots/phase_d/baseline/D3_hex_salt_hash_file.png` | Creating `alice_hex.txt` with the salt as plain hex |
| 4 | `../screenshots/phase_d/baseline/D4_hashcat_cracked_12345678.png` | Hashcat result: `Cracked`, with `12345678` recovered (mode 1420) |
