# Direction artistique — PwnPatrol

## Palette

| Nom | Hex | Usage |
|---|---|---|
| Noir terminal | `#0B0F14` | fond, écran de terminal |
| Bleu nuit | `#14202E` | dégradé, boîtes du schéma |
| Rouge patrouille | `#E63946` | accent principal, radar, prompt `>_` |
| Bleu désassemblage | `#3A86FF` | adresses et opcodes en filigrane |
| Jaune alerte | `#FFD166` | contour du bouclier, ligne de capacités |
| Blanc cassé | `#F4F7FA` | texte principal |

La palette reprend les trois couleurs de la bannière ASCII du code réel (`Fore.RED`, `Fore.BLUE`, `Fore.YELLOW` dans `pwnpatrol.py`) : la DA prolonge l'identité existante au lieu d'en inventer une.

## Motif

Bouclier de patrouille portant un prompt `>_` (l'outil inspecte, il n'exploite pas), cercles de radar derrière, adresses et mnémotechniques (`push rbp`, `call puts@plt`, `NX PIE RELRO`) en filigrane — le vocabulaire exact des sorties de l'outil. Aucun logo de marque, icône vectorielle originale.

## Typographie

Sans système (Segoe UI / Helvetica / Arial) pour le titre et la tagline, monospace (Consolas / Menlo) pour tout ce qui évoque le terminal. Aucune police externe : le SVG reste autonome dans GitHub, clair comme sombre (fond explicite).

## Déclinaisons

- `assets/banner.svg` : 1280×640, tagline exacte du README (« Fast Python CLI for quick pwn binary checks »), statut honnête affiché (« Version 1.0 — lab / CTF autorisé uniquement »).
- `assets/architecture.svg` : 1280×720, flux binaire → CLI → modules `utils/` → outils externes → terminal, avec l'hypothèse sur le mapping des outils externes écrite dans le schéma.
