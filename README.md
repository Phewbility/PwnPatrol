# PwnPatrol

Fast Python CLI for quick pwn binary checks: functions, assembly, C pseudo-code, library-call tracing, and hardening checks.

> For use on binaries you own or are explicitly authorised to analyse (lab, CTF, or written permission).

## Features

Verified from the existing project documentation:

- Display functions with their addresses.
- Show assembly code for a specified function.
- Show C pseudo-code for a specified function.
- Trace library calls using `ltrace`.
- Run security checks using `checksec` and `hardening-check`.
- Run a full analysis with a single command.

## Prerequisites

- Python 3
- `pip`
- `radare2`

The tracing and hardening features also rely on the external tools named above (`ltrace`, `checksec`, `hardening-check`) being available on your system.

## Installation

```bash
git clone https://github.com/Phewbility/PwnPatrol.git
cd PwnPatrol
pip install -r requirements.txt
```

A `requirements.sh` script is also present in the repository; review it before running it, as with any shell script.

## Usage

Examples from the existing documentation:

```bash
# Full / security-oriented check (example from the original README)
python3 pwnpatrol.py -f -s binary.bin

# Assembly for a specific function (example from the original README)
python3 pwnpatrol.py binary.bin -a main
```

Run the tool against a binary from your own lab or a CTF challenge you are authorised to work on.

## Repository structure

```text
.
├── pwnpatrol.py          # Main entry point
├── requirements.txt      # Python dependencies
├── requirements.sh       # Setup helper script (review before running)
└── utils/
    ├── assembly_code.py
    ├── check_security.py
    ├── colors.py
    ├── decompiled_code.py
    ├── find_functions.py
    └── find_libraries.py
```

## Status and limitations

- Public project last updated on GitHub in June 2024; treat it as a small, focused lab/CTF utility rather than a maintained product.
- Output quality depends on the external tools above and on the target binary.
- The full flag list should be confirmed against `python3 pwnpatrol.py --help` on your machine before relying on options beyond the examples above.

## Licence

MIT — see [LICENSE](LICENSE).
