---
name: vps-bridge-sync
description: Synchronise un projet local vers un VPS via Syncthing et exécute Claude CLI en mode non-interactif via SSH — permet d'utiliser Claude sur serveur distant sans risque de ban local.
trigger: quand Ivan veut lancer Claude sur un VPS pour des tâches batch longues ou pour contourner les limitations d'usage
source_video: https://www.youtube.com/watch?v=X_Zmkg2_xr8
source_analysis: claude-weekly/2026-12-07/analyses/X_Zmkg2_xr8-claude-code-ban-alternatives.md
gemini_score: 9/10
proposed_date: 2026-12-07
status: À REVIEW (ne pas déployer sans validation Ivan)
---

# Skill : vps-bridge-sync

## Problème résolu
Risque de ban de compte Claude après forte consommation de tokens, ou besoin d'exécuter Claude en batch sur serveur distant sans l'interface locale.

## Solution
Syncthing pour la sync bi-directionnelle des fichiers projet → SSH pour exécuter `claude -p` en mode non-interactif sur le VPS.

## Pattern d'implémentation
```bash
# 1. Configurer Syncthing sur local + VPS (dossier partagé)
# 2. Exécuter Claude en mode non-interactif :
ssh -F .ssh/config claude-vps "cd /home/claude/Projects/NomDuProjet && claude -p 'ton prompt ici'"

# 3. Récupérer les outputs via Syncthing (automatique)
```

## Cas d'usage Ivan
- Génération en masse de descriptions produits pour PURESOLE
- Scripts SEO batch pour TempleTwins
- Agents veille tournant en continu sans monopoliser la machine locale
- Fallback si compte Claude local est limité / banni

## Architecture proposée
```
Machine Ivan (locale)       VPS Claude
├── CLAUDE.md          ←→  ├── CLAUDE.md (syncthing)
├── skills/            ←→  ├── skills/
├── Projects/          ←→  ├── Projects/
└── prompts/           ←→  └── prompts/
                            └── claude -p (exécution)
```

## Notes
- VPS recommandé : IP US/EU propre (pas VPN résidentiel)
- Syncthing : gratuit, E2E chiffré, aucun cloud intermédiaire
- Budget estimé : ~$5-10/mois pour VPS 2GB RAM
