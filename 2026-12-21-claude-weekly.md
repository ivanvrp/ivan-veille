# Claude Weekly — 2026-12-21

## Statut
- Must-watch YouTube : 0 · Nice : 0 · Skip : 0
- Analyses Gemini : indisponibles (aucune vidéo YouTube datée <14j vérifiable trouvée ; WebSearch ne renvoie pas d'URL youtube.com/watch exploitables). Aucun ID inventé.
- Skills proposés : 0

## Claude Code — releases (2.1.345 → 2.1.353)
- 2.1.353 (18/12) : **Skills depuis serveurs MCP en GA** ; auto mode lit les règles deny/soft_deny/hard_deny ; `ctrl+x d` refuse et passe au suivant.
- 2.1.352 (17/12) : `/code-review --stack` ; règles MCP au niveau paramètre, ex. `mcp__github__create_pull_request(repo:acme*)` ; `/diff` multi-repos ; `/fast` sur Opus 5.5 via Google Cloud.
- 2.1.349 (16/12) : MCP event subscriptions (beta) ; plugin Claude Platform (docs API) ; `CLAUDE_CODE_WEB_SEARCH_MODEL` ; limite subagents 20 → 64.
- 2.1.348 (15/12) : `attachments` dans hooks UserPromptSubmit ; cloud `/memory`.
- 2.1.347 (14/12) : `/desktop` ; **breaking** : avec `CLAUDE_CONFIG_DIR`, `~/.claude` n'est plus chargé ; règles Bash `rm *` ne couvrent plus via `xargs`.
- 2.1.345 (10/12) : reprise de workflows échoués (`p` dans `/workflows`) ; `/changelog` remplace `/release-notes`.

## Anthropic officiel
- 17/12 Introducing Claude Conjectures — https://www.anthropic.com/conjectures
- 16/12 Model Hardware Standard avec Arm
- 10/12 Mise à jour risk assessments alignment / AI R&D
- Skills over MCP (tasks & more) — https://claude.com/resources/articles/skills-over-mcp-tasks-and-more

## MCP servers officiels
- v2.9.0 publié le 18/12 avec correctifs de sécurité : filesystem GHSA-rppc-7pwm-qf4p et git GHSA-3vc8-qc33-7g2j → **mettre à jour si utilisés**.

## Shopify / e-com (pistes, non vidéo)
- Shopify AI Toolkit (plugin Claude Code : Admin API, Liquid, CLI, validation GraphQL/Liquid) — https://taku.ai/blog/claude-shopify-skill
- Packs communautaires de skills Shopify (à auditer avant install) — https://github.com/dainostore/shopify-ai-skills , https://www.get-ryze.ai/blog/claude-skills-every-shopify-merchant-should-set-up

## Insight
Skills GA via MCP + règles MCP fines : le pattern « 1 MCP par système (Shopify) + skills fines dessus » est maintenant le chemin officiel.

## Sources non récupérées
Reddit r/ClaudeAI (non tenté en fetch direct, pas de fallback utile), YouTube (pas d'URL vidéo valide).
