# SecureChat: Secure Chat Application (CY2004 Cyber Security Project)

SecureChat is a client-server chat application written in Python. Users register, log in, and exchange private messages through a central server. You can chat from a terminal or from a web browser.

The project has two versions, plus the course documents and the test evidence.

| Folder | What it is |
|---|---|
| [`Baseline/`](Baseline/README.md) | Phase A build. Works, and has known weaknesses that Phases B and D examine. |
| [`Hardened/`](Hardened/README.md) | Phase D build. Fixes the main weaknesses of the baseline. Use this one for normal use. |
| [`docs/`](docs/README.md) | Reports: threat assessment, malware study, security evaluation, and the consolidated report. |
| [`screenshots/`](screenshots/README.md) | Evidence screenshots for every phase, with an index. |

Neither version is meant for production use. Run the tests and attacks only on machines you own, in an isolated lab.

## 1. Security Design at a Glance

| Area | Baseline | Hardened |
|---|---|---|
| Key exchange | Diffie-Hellman, 2048-bit (RFC 3526 group 14) | Diffie-Hellman, 3072-bit (RFC 7919 ffdhe3072) |
| Authentication of the key exchange | None | RSA-PSS signature over both DH values |
| Key derivation | SHA-256 of the shared secret | HKDF-SHA256 |
| Message encryption | AES-256-CBC (no integrity check) | AES-256-GCM (encryption and integrity) |
| Password storage | Salted SHA-256 | Argon2id |
| Browser key check | None | The page checks the bridge's signature with a pinned key |

Known limits of the hardened build: the server still reads messages (it is not end-to-end encrypted), there are no session tokens or replay counter, and some Phase B findings are still open. The full list is in [`Hardened/README.md`](Hardened/README.md).

## 2. Repository Layout

```
Cyber-Project/
├── README.md                  This file
├── .gitignore                 Keeps private keys and test data out of Git
├── Baseline/                  Phase A version
│   ├── README.md
│   ├── server.py  client.py  client_ui.py
│   ├── crypto.py  authentication.py  config.py
│   ├── requirements.txt
│   └── UI/                    Web page: index.html, app.js, style.css, logo.svg
├── Hardened/                  Phase D version
│   ├── README.md
│   ├── server.py  client.py  client_ui.py
│   ├── crypto.py  authentication.py  config.py  gen_keys.py
│   ├── requirements.txt
│   ├── UI/                    Web page (ui_public_key.js is created by gen_keys.py)
│   ├── tests/                 test_hardened.py (11 tests), browser_check.py
│   └── tools/mitm_lab.py      Lab proxy for the man-in-the-middle test
├── docs/
│   ├── README.md
│   ├── SecureChat_Project_Report.docx          Consolidated report, Phases A to D
│   ├── Security_Evaluation.md                  Baseline vs hardened attack results
│   ├── Security_Evaluation_Baseline_and_Hardened.docx
│   └── Phase_B_Threat_Assessment.md
└── screenshots/
    ├── README.md              Index of every screenshot and what it shows
    ├── phase_a/               Baseline server and chat
    ├── phase_b/nmap/          Port and service scans
    ├── phase_b/cvss/          CVSS calculator results (10 vulnerabilities)
    ├── phase_d/baseline/      Baseline attacks: Wireshark, hashid, hashcat
    └── phase_d/hardened/      Hardened build: Wireshark, Argon2id, tests, hashcat
```

## 3. Quick Start

Each version has its own README with the full steps. In short:

```bash
# Baseline
cd Baseline
pip install -r requirements.txt
python server.py            # terminal 1
python client.py            # terminal 2 (or: python client_ui.py, then open http://127.0.0.1:8000)

# Hardened
cd Hardened
pip install -r requirements.txt
python gen_keys.py          # first time only: creates keys/ and UI/ui_public_key.js
python server.py
python client_ui.py
python -m unittest tests.test_hardened -v   # 11 tests, from the Hardened folder
```

The hardened client needs `keys/server_public.pem` in its folder. `gen_keys.py` creates it. If the client runs on another computer, copy the file over.

## 4. Requirements

- Python 3.10 or newer (tested with Python 3.13 on Linux)
- `pip` to install the libraries in each `requirements.txt`
- A browser for the web client (Chrome, Firefox or Edge), opened at `127.0.0.1` or `localhost`
- Optional: Wireshark, Nmap, Hashcat, Playwright (for the lab tests in `docs/`)

## 5. Before You Share or Upload This Project

- Do not commit `keys/*.pem`. They are created by `gen_keys.py` and are already excluded by `.gitignore`.
- Do not commit `credentials.txt`. The program creates it on first run. Test hashes in it are not secrets, but they are not needed either.
- The lab files from the Phase D tests (`short.txt`, `alice_hex.txt`, `alice_argon2.txt`) are excluded for the same reason.

## 6. Documents and Evidence

- [`docs/README.md`](docs/README.md) lists every report and what it covers.
- [`screenshots/README.md`](screenshots/README.md) lists every screenshot, with its figure number in the report.
- The consolidated report in `docs/` covers the four project phases. Its Phase C section is the corrected malware study.

## 7. Authors

Team members: [add names, roll numbers and section].
Course: CY2004 Cyber Security, FAST School of Computing, NUCES.
