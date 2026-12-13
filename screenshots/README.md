# Screenshots: Index

Every screenshot in this project, grouped by phase. The "Report figure" column matches the figure numbers in the Security Evaluation (`docs/Security_Evaluation.md`).

## Phase A: Baseline run (`phase_a/`)

| File | What it shows |
|---|---|
| `A1_baseline_server_started.png` | The baseline server started and waiting for clients on port 8080 |
| `A2_baseline_web_chat.png` | A private chat between alice and bob in the browser client |
| `Screenshot_2026-11-10_13_18_58.png` | Baseline run. Not yet described in the report. Check before submitting |
| `Screenshot_2026-11-10_13_20_38.png` | Baseline run. Not yet described in the report. Check before submitting |
| `Screenshot_2026-11-10_13_23_37.png` | Baseline run. Not yet described in the report. Check before submitting |

## Phase B: Threat and vulnerability assessment (`phase_b/`)

### Nmap scans (`phase_b/nmap/`)

| File | What it shows |
|---|---|
| `nmap_scan1_port_check.png` | Only the server running: port 8080 open, port 8000 closed |
| `nmap_scan2_version_scan.png` | Version scan with the web bridge running. The banner and login page HTML are disclosed on port 8000 |
| `nmap_scan3_aggressive.png` | Aggressive scan (`-A`) with extra fingerprinting |
| `nmap_scan4_os_and_summary.png` | OS guesses and scan summary |

### CVSS calculator results (`phase_b/cvss/`)

One file per vulnerability, from the FIRST CVSS v3.1 calculator.

| File | Vulnerability | Score |
|---|---|---|
| `cvss_V1_6.8.png` | V1: Unauthenticated Diffie-Hellman key exchange | 6.8 |
| `cvss_V2_7.1.png` | V2: `credentials.txt` unprotected on disk | 7.1 |
| `cvss_V3_5.5.png` | V3: Fast salted SHA-256 for passwords | 5.5 |
| `cvss_V4_5.3.png` | V4: AES-CBC without a MAC | 5.3 |
| `cvss_V5_3.7.png` | V5: Plain SHA-256 as key derivation | 3.7 |
| `cvss_V6_6.5.png` | V6: No brute-force protection | 6.5 |
| `cvss_V7_7.5.png` | V7: No connection limits | 7.5 |
| `cvss_V8_4.9.png` | V8: Server decrypts and reads messages | 4.9 |
| `cvss_V9_V11_5.3.png` | V9 (username enumeration) and V11 (verbose banner) | 5.3 |
| `cvss_V10_3.1.png` | V10: No replay protection | 3.1 |

## Phase D: Attack simulation and hardening (`phase_d/`)

### Baseline attacks (`phase_d/baseline/`)

| File | Report figure | What it shows |
|---|---|---|
| `D1_wireshark_baseline_handshake.png` | 1 | Wireshark follow-stream of `POST /api/handshake`. The DH values are readable |
| `D2_hashid_identifies_sha256.png` | 2 | `hashid` output for the stored hash. SHA-256 is identified |
| `D3_hex_salt_hash_file.png` | 3 | `alice_hex.txt`, with the salt as plain hex for Hashcat |
| `D4_hashcat_cracked_12345678.png` | 4 | Hashcat result: `Cracked`, with `12345678` recovered (mode 1420) |

### Hardened build (`phase_d/hardened/`)

| File | What it shows |
|---|---|
| `H01_wireshark_pinned_bridge_key.png` | Browser loads `/ui_public_key.js` with the pinned RSA-PSS public key |
| `H02_wireshark_signed_handshake.png` | Signed browser handshake. The response is larger because it carries the RSA-PSS signature |
| `H03_wireshark_encrypted_traffic.png` | Port 8080 after the handshake: base64 lines of encrypted bytes, no chat text |
| `H04_wireshark_packet_overview.png` | Packet overview of the hardened build (loopback capture) |
| `H05_argon2id_credentials_file.png` | `credentials.txt` on the hardened build: one Argon2id hash per user |
| `H06_tests_11_passed.png` | `python -m unittest tests.test_hardened -v`: 11 tests, all OK |
| `H07_hashcat_mode70000_start.png` | Hashcat mode 70000 (Argon2id) started on the alice hash |
| `H08_hashcat_mode70000_memory_error.png` | Same run stopped: not enough allocatable memory on both devices. No password recovered |
| `H09_wireshark_stream_extra_a.png` | Not yet described in the report. Check before submitting |
| `H10_wireshark_stream_extra_b.png` | Not yet described in the report. Check before submitting |

## Notes

- Files marked "Not yet described" are kept for reference. Add a caption or remove them before submission.
- The Phase D zip also contained `credentials.txt`, `short.txt` and the cracking input files. They are not in this folder and are not needed to view the screenshots.
