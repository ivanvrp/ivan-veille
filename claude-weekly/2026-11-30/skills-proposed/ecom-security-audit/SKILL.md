# Skill: ecom-security-audit

**Source:** Vidéo "Anthropic Just Released the New Rules of Claude Code" (youtube.com/watch?v=8Pg6G5h05hk)
**Proposé le:** 2026-11-30
**Statut:** À REVIEWER PAR IVAN — non déployé

## Description

Skill qui audite la configuration sécurité Claude Code d'un projet e-commerce (CLAUDE.md, settings.json, permissions) et propose les hard_deny et règles manquantes pour protéger les données sensibles.

## Ce que le skill vérifie

1. **Clés API exposées** : Shopify Admin API key, Stripe, PayPal — présence dans les chemins surveillés
2. **Fichiers .env** : Vérifier que Read(.env) est dans les deny rules
3. **CLAUDE.md audit** : Identifier les instructions redondantes avec Opus 5.5+ (via /doctor prompt-audit)
4. **Mode Auto settings** : Vérifier que les environnements de confiance sont bien définis
5. **Sandbox recommandations** : Identifier les tâches qui devraient tourner en sandbox

## Output

Rapport markdown avec :
- Liste des vulnérabilités trouvées (HIGH / MEDIUM / LOW)
- Bloc JSON `settings.json` prêt à copier-coller avec les corrections
- CLAUDE.md nettoyé des lignes inutiles

## Valeur Ivan

- Protection des revenus TempleTwins/PURESOLE contre accidents ou fuites
- Conformité basique RGPD (pas d'exposition données clients)
- Tranquillité d'esprit pour opérations autonomes de Claude

## Effort implémentation : 1-2h
