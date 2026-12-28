# Claude Weekly — 2026-12-28

## Officiel
- **Claude Opus 5.6 / Sonnet 5.6** (21 déc) : https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 — 1M contexte, Opus $4/$20, Sonnet $2/$10 par M tokens.
- Claude Conjectures (17 déc), Model Hardware Standard avec Arm (16 déc), updates risk report (10 déc) : hors focus.
- **Claude Code 2.1.347 → 2.1.358** : 2.1.354 = modèles 5.6 par défaut, transfert de fichiers connecteurs, `sandbox.filesystem.ask`, Shift+Up/Down pour l'effort. 2.1.353 = **skills depuis serveurs MCP en GA**. 2.1.352 = `/code-review --stack`, règles deny/ask par paramètre MCP. 2.1.349 = abonnements d'événements MCP (beta), limite subagents 20→64. 2.1.347 = breaking : `CLAUDE_CONFIG_DIR` ne charge plus `~/.claude`, `Bash(rm *)` ne couvre plus `xargs`.
- **MCP servers** : correctif sécurité GHSA-wmqp-mjqx-wrvr (serveur git, 25 déc), release v2 en cours.
- Usage limits x2 temporaire sur plans payants du 21 déc au 3 jan (selon vidéo, non vérifié sur page officielle).

## Must-watch (analysées Gemini)
1. **Opus 5.6 Is Blowing My Mind (Tested)** — https://www.youtube.com/watch?v=nBIWhEUmnzw — utilité 9/10. Boutique complète en un prompt, images/vidéos générées par code. Analyse : `claude-weekly/2026-12-28/analyses/`
2. **Claude Code v2.1.354 — Opus and Sonnet 5.6 Arrival** — https://www.youtube.com/watch?v=BGyI4BYhstk — 8/10. Récap des nouveautés de la release.
3. **Claude Computer Use with Opus 5.6** — https://www.youtube.com/watch?v=FBqiBpiCiME — 5/10. Autonome mais lent, sans sandbox.

Note : scores et chaînes (créateurs, vues, dates) non vérifiés, la recherche ne donne pas ces métadonnées. Tier S non confirmé pour ces vidéos.

## Nice
- Claude Opus 5.6: how to prompt it for bigger jobs — https://www.youtube.com/watch?v=REIB4IcOh3U (analyse Gemini : échec, forte demande)
- Japonais, top 10 nouveautés — https://www.youtube.com/watch?v=IBV1g9YeLjw (hors fr/en)
- https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools/shopify-connector-for-claude (connecteur Shopify officiel)
- https://dev.to/raxxostudios/how-to-automate-shopify-with-claude-code-and-the-admin-api-23o7
- https://n8n.io/workflows/13594-handle-e-commerce-support-orders-and-inventory-with-claude-shopify-and-slack/

## Skip
- Vidéos "Leak" (64hGi-04Mx8), titres génériques "Claude Opus 5.6" sans détail, fiches vendeur/Fiverr.
- Reddit r/ClaudeAI : non collecté (403 connu, aucun fallback concluant).

## Skills proposés (3, à reviewer, JAMAIS déployés auto)
- `shopify-storefront-generator` (le plus solide)
- `shopify-connector-file-sync` (idée vague)
- `shopify-bulk-admin-operator` (risque élevé)
Dossier : `claude-weekly/2026-12-28/skills-proposed/`

## Insight
Opus/Sonnet 5.6 + skills MCP en GA : l'intérêt pour Ivan est le connecteur Shopify officiel plus les skills livrés par MCP, plutôt que de nouveaux outils.
