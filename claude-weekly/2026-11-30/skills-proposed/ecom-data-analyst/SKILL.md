# Skill: ecom-data-analyst

**Source:** Vidéo "Claude Skills over MCP: Tools Get Workflows, But Check the Rollout" (youtube.com/watch?v=9H3d_uWeAeE)
**Proposé le:** 2026-11-30
**Statut:** À REVIEWER PAR IVAN — non déployé

## Description

Skill d'analyse des données e-commerce (ventes, marketing, avis clients) utilisant les Long Jobs de Skills over MCP pour des analyses profondes en arrière-plan. Produit rapports structurés + recommandations actionnables.

## Cas d'usage pour Ivan

- Analyse mensuelle des ventes TempleTwins par produit / canal / région
- Détection des produits PURESOLE sous-performants vs top-sellers
- Synthèse des avis clients → extraction pain points et thèmes récurrents
- Rapport ROAS par campagne (Meta Ads, TikTok Ads)
- Forecast stock basé sur vélocité de vente

## Pattern d'invocation

```
"Analyse les performances de mes 3 derniers mois sur Shopify et propose les 3 optimisations les plus impactantes"
→ Claude lance un Long Job en arrière-plan
→ Résultat : rapport markdown structuré avec KPIs et actions classées par impact
```

## Prérequis

- Connexion MCP Shopify (Admin API)
- Optionnel : connexion MCP Google Analytics ou Polar Analytics
- Claude Code v2.1.331+ avec Skills over MCP activé

## Valeur Ivan

- Économise 2-3h/semaine d'analyse manuelle
- Identifie les tendances avant qu'elles ne soient évidentes
- Base de données structurée pour décisions produit / marketing
