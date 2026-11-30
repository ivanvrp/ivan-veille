# Skill: shopify-workflow-manager

**Source:** Vidéo "Claude Skills over MCP: Tools Get Workflows, But Check the Rollout" (youtube.com/watch?v=9H3d_uWeAeE)
**Proposé le:** 2026-11-30
**Statut:** À REVIEWER PAR IVAN — non déployé

## Description

Skill qui orchestre les workflows courants de gestion de boutique Shopify via Skills over MCP (beta Claude Code 2.1.331+). Il guide Claude pas à pas dans des processus structurés avec confirmation (elicitation) pour les actions critiques.

## Cas d'usage pour Ivan (TempleTwins + PURESOLE)

- `add_new_product` : Brief produit → description SEO → titre + tags → prix (confirmation) → variantes → publication
- `update_inventory` : CSV fournisseur → mise à jour stocks → alerte ruptures
- `manage_customer_orders` : Vue des commandes en attente → traitement ou relance
- `bulk_price_update` : Modifier les prix d'une collection entière (avec confirmation obligatoire)

## Prérequis techniques

- Claude Code v2.1.331 ou plus récent
- Plan Pro, Max ou Ultra
- Serveur MCP Shopify AI Toolkit (open source, disponible sur GitHub Shopify)
- Support du protocole revision 2026-07-28 ou plus récent

## Pattern d'implémentation (MVP)

```bash
# 1. Ajouter le Shopify AI Toolkit MCP
claude mcp add shopify --transport http https://mcp.shopify.com/

# 2. Créer le SKILL.md dans .claude/skills/shopify-workflow-manager/SKILL.md
# Ce fichier documente les workflows disponibles et les patterns de confirmation

# 3. Invocation
# Dans Claude Code : /shopify-workflow-manager
# Puis : "Lance le workflow add_new_product pour une nouvelle collection streetwear"
```

## Valeur Ivan

- Réduit le risque d'erreurs sur actions irréversibles (prix, suppression produits)
- Standardise les processus de lancement produit TempleTwins
- Accélère l'onboarding de nouveaux produits PURESOLE (dropship CSV → Shopify en < 5 min)

## Estimation effort implémentation

3-5h pour MVP (avec Shopify AI Toolkit déjà installé)
