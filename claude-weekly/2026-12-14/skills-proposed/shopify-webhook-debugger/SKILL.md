# Skill : shopify-webhook-debugger

**Source vidéo :** https://www.youtube.com/watch?v=0jSE0NABcY8  
**Analyse Gemini :** 2026-12-14  
**Statut :** PROPOSÉ — revue manuelle requise par Ivan

## Description

Skill Claude Code pour déboguer les webhooks Shopify et les erreurs d'API de commande.

Analyse les logs d'erreurs d'un webhook Shopify ou d'une commande d'achat, reproduit le test dans un navigateur sandboxé, identifie le problème DOM/API et propose un patch validé.

## Cas d'usage Ivan

- TempleTwins : webhook de fulfillment qui échoue silencieusement
- PURESOLE : erreurs d'API dropship (commandes perdues, stock désynchronisé)
- Réduction du temps de debug de ~2h à ~15 min

## Comportement attendu

```
Input : URL webhook + payload JSON + logs d'erreur
Process :
  1. Analyse des logs → identification du pattern d'erreur
  2. Reproduction dans navigateur sandboxé
  3. Inspection DOM/réseau/console
  4. Génération du patch + test de validation
Output : diff de code + explication + commande de re-test
```

## Prérequis

- Claude Code avec Remote Control activé (2.1.339+)
- Shopify Admin API credentials dans MCP ou env vars
- Node.js pour tests locaux

## ⚠️ Revue manuelle requise

Ce skill n'est PAS déployé automatiquement. Ivan doit :
1. Valider le cas d'usage
2. Ajuster le scope (TempleTwins only vs both stores)
3. Définir les permissions d'accès API
