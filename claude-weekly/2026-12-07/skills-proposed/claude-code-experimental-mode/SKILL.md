---
name: claude-code-experimental-mode
description: Active le Code Mode expérimental de Claude Code pour les tâches multi-étapes — réduit la consommation de contexte en regroupant les appels d'outils en un script unique.
trigger: quand Ivan lance une session de dev longue (Shopify CLI, scripts batch, refactoring multi-fichiers)
source_video: https://www.youtube.com/watch?v=bWZ7tZVvo5Q
source_analysis: claude-weekly/2026-12-07/analyses/bWZ7tZVvo5Q-claude-code-new-code-mode.md
gemini_score: 8/10
proposed_date: 2026-12-07
status: À REVIEW (ne pas déployer sans validation Ivan)
---

# Skill : claude-code-experimental-mode

## Problème résolu
Claude Code alterne normalement entre exécution/lecture/réflexion/répétition, ce qui charge le contexte inutilement sur les longues sessions (dev Shopify, scripts de migration, etc.)

## Solution
Activer `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` : Claude écrit un script unique chaînant toutes les commandes, seul le résultat final revient dans le contexte.

## Usage
```bash
# Ajouter dans .claude/settings.json ou lancer avec :
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

## Cas d'usage Ivan
- Sessions de dev Shopify CLI longues (TempleTwins / PURESOLE)
- Scripts batch de mise à jour produits
- Refactoring multi-fichiers templates Liquid
- Génération en masse de descriptions produits

## Notes
- Feature expérimentale (opt-in) — peut changer
- Vérifier le comportement sur Claude Code v2.1.334+
