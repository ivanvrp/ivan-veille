# Analyse Gemini — bWZ7tZVvo5Q — Claude Code New Code Mode (Shorts)

**URL** : https://www.youtube.com/watch?v=bWZ7tZVvo5Q
**Date** : ~26 novembre 2026
**Durée** : ~1 min (Short)

## Résumé exécutif (3 lignes max)
- Claude Code introduit le "Code Mode (expérimental)" pour regrouper tous les appels d'outils en un seul script, préservant la mémoire contextuelle.
- Le mode évite l'accumulation de tours de va-et-vient inutiles dans le contexte en ne renvoyant que le résultat final.
- Activé par une simple variable d'environnement (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`).

## Concepts clés avec timestamps
- [00:00] Code Mode (expérimental) : Nouveau mode pour économiser le contexte en exécutant un script unique pour enchaîner les appels d'outils.
- [00:06] Fonctionnement normal : Claude alterne entre exécution de commande, lecture, réflexion et répétition, alourdissant le contexte.
- [00:15] Fonctionnement Code Mode : Écrit un script unique chaînant les commandes ; seul le résultat final revient à Claude.
- [00:22] Activation (Opt-in) : Désactivé par défaut, activé via une variable d'environnement.

## Code/prompts/commandes verbatim
```
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1
```

## Patterns réutilisables pour Ivan
- Optimisation des limites de contexte sur les tâches complexes multi-étapes.
- Utilisation de variables d'environnement pour tester des fonctionnalités expérimentales de l'IA.

## Skill_potential
`claude_code_experimental_mode` : Skill permettant de basculer automatiquement en mode script unifié lors de tâches de développement complexes sous Claude Code pour préserver le cache de contexte.

## Score utilité 0-10 pour Ivan
**8/10** (très utile pour optimiser les limites de tokens lors des sessions de dev Shopify/Shopify CLI sous Claude Code)
