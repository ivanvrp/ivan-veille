# Claude Skills over MCP: Tools Get Workflows, But Check the Rollout
**URL:** https://www.youtube.com/watch?v=9H3d_uWeAeE
**Date estimée:** ~26 Nov 2026 (< 7j)
**Score:** 7/10 (must-watch)

## Résumé exécutif
Anthropic lance "Skills Over MCP" pour Claude, intégrant outils et **guidance de workflow** via serveur. Cela permet à Claude d'exécuter des tâches plus longues et de **demander confirmation** pour des actions critiques, comme des changements de boutique e-commerce. Les transferts de fichiers sont également en déploiement, offrant à Ivan des capacités d'automatisation et de gestion de ses opérations e-commerce plus structurées et sécurisées.

## Concepts clés avec timestamps
- **[00:00] Problématique Outils IA seuls** : Les outils IA (comme Claude) sont utiles mais n'expliquent pas toujours comment les utiliser au mieux ou les intégrer dans des workflows complexes.
- **[00:04] Skills Over MCP (nouveauté Anthropic)** : Permet à un serveur externe de fournir des outils à Claude *avec une guidance de workflow* explicite, améliorant l'efficacité et la pertinence des actions de l'IA.
- **[00:11] Guidance de workflow pour changements de boutique** : Un exemple concret est un serveur qui fournit un workflow pour changer une boutique e-commerce, guidant Claude pas à pas au lieu de le laisser "deviner" les étapes. La guidance est chargée uniquement quand nécessaire.
- **[00:20] Accès Bêta** : La fonctionnalité est en bêta publique pour les plans Claude Pro, Max et Ultra, ainsi que Claude Code. Pour les équipes, un administrateur doit l'activer. L'accès Enterprise viendra plus tard.
- **[00:30] Tâches (Long Jobs)** : Permettent à un serveur de déléguer des tâches longues à Claude, qui peut les exécuter en arrière-plan sans intervention constante.
- **[00:40] Elicitation (Ask for Input)** : Le serveur peut demander des confirmations ou des inputs spécifiques à l'utilisateur pendant l'exécution d'une tâche.
- **[00:51] Transferts de fichiers (File Uploads)** : Une autre extension majeure en cours de déploiement, permettant l'envoi de fichiers à Claude.

## Code/prompts/commandes verbatim
La vidéo est une annonce conceptuelle, aucun code, prompt ou commande n'est montré.

## Patterns réutilisables pour Ivan
1. **Workflows Guidés pour Shopify/Dropship :** Skill `shopify_workflow_manager` orchestrant add_new_product, update_inventory, manage_customer_orders
2. **Confirmation d'Actions Critiques (Elicitation) :** Avant campagnes pub ou modifications de prix globales
3. **Gestion de Tâches Longues (Tasks) :** Analyses d'avis clients, génération de 50 descriptions produit en arrière-plan
4. **Intégration de Fichiers (File Uploads) :** Upload CSV inventaire fournisseur → mise à jour Shopify automatique

## Skill_potential
1. **Skill `shopify_workflow_manager`** : Orchestrer add_new_product, update_inventory, manage_customer_orders avec étapes d'élicitation pour confirmations
2. **Skill `ecom_data_analyst`** : Analyser ventes/marketing/avis → rapports + recommandations via long jobs Gemini

## Score utilité 0-10 pour Ivan
**9/10**
