# PwnPatrol

![PwnPatrol](assets/banner.svg)

## Illustration, DA et schéma d'exécution

![Schéma d'exécution PwnPatrol](assets/architecture.svg)

```mermaid
flowchart LR
  BIN[Binaire cible<br/>lab / CTF autorisé] --> CLI[pwnpatrol.py<br/>argparse -f -a -c -s -l -A]
  CLI --> U1[utils/ analyse<br/>fonctions · assembleur · pseudo-C]
  CLI --> U2[utils/ sécurité<br/>check_security · trace ltrace]
  U1 --> EXT[Outils externes supposés<br/>radare2 · checksec · hardening-check]
  U2 --> EXT
  CLI --> OUT[Sortie terminal colorée<br/>colorama · bannière pyfiglet]
```

### État vérifié, divergences

- **Cahier Hexa : manquant.** Aucun cahier PwnPatrol dans `Dashboard-Projets`, branche `hexa/cahiers-des-charges`, dossier `cahiers/` (vérifié le 14 décembre 2026) — rien à confronter, aucune exigence inventée.
- **Tests réellement exécutés : aucun.** Lecture statique de `pwnpatrol.py` (`master`, commit `756dd0c`) et du README ; l'outil n'a pas été lancé ici, aucun binaire de test, aucun test automatisé dans la structure connue du dépôt.
- **Hypothèses à confirmer :** le rôle exact de `radare2` par module `utils/` (les modules n'ont pas été relus un par un), le contenu de `requirements.txt` / `requirements.sh`, et la présence réelle de `ltrace` / `checksec` / `hardening-check` sur la machine cible.
- **Divergence README/code corrigée ci-dessous :** l'exemple `-f -s` n'est pas l'analyse complète ; c'est `-A/--analyze` (qui force assembleur et pseudo-C sur `main`).
- Détail code : en fin d'exécution, le script supprime un éventuel fichier littéralement nommé `&1` dans le répertoire courant — comportement à connaître avant de lancer l'outil dans un dossier de travail.

---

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

Flag list verified against `pwnpatrol.py` on `master` (argparse): `-f/--functions`, `-a/--assembly FUNCTION`, `-c/--code FUNCTION`, `-s/--security` (runs both `check_security` and `check_hardening`), `-l/--libraries` (ltrace), `-A/--analyze` (full analysis: functions + assembly/code of `main` + security + libraries). Note the example above (`-f -s`) is *not* the full analysis — that is `-A`.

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
