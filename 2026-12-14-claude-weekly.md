# Claude Weekly — 2026-12-14

> Routine `veille-claude weekly` · Deep-dive Claude / Claude Code / Skills / MCP  
> Focus Ivan : solo founder TempleTwins (streetwear Shopify) + PURESOLE (dropship)

---

## 🔥 MUST-WATCH

Aucune vidéo n'a atteint le seuil de score ≥ 7 cette semaine. Les candidats les plus forts sont classés en NICE. La meilleure vidéo analysée par Gemini (0jSE0NABcY8) obtient un **score utilité de 9/10 pour Ivan** — recommandée en priorité.

---

## 📺 NICE (5 vidéos — score 4-6)

### 1. "Claude Code Snuck in 7 Updates in 2 Weeks" (10 min) ⭐
- **URL :** https://www.youtube.com/watch?v=0jSE0NABcY8
- **Score :** 6/10 · **Gemini 9/10 pour Ivan**
- **TL;DR :** Résumé des 7 updates Claude Code (2.1.336→2.1.346, déc 3-11) : agents async, Slack beta, Android preview, Agent SDK 1M tokens, Remote Control, nouvelle interface VS Code.
- **Micro-action :** Activer Remote Control (`claude remote`) et tester le déclenchement depuis Slack sur un mini-task dropship.

### 2. "Claude Code's New Look in VS Code: What Changed (Beginner's Tour)"
- **URL :** https://www.youtube.com/watch?v=H6KEjwICAn4
- **Score :** 5/10 · **Gemini : échec quota**
- **TL;DR :** Tour de la nouvelle interface VS Code Claude Code (activée par défaut depuis 2.1.339, 7 déc). Comparaison avant/après pour les débutants.
- **Micro-action :** Ouvrir VS Code + Claude Code pour voir les changements si pas encore fait.

### 3. "Claude Code Skills vs MCPs: Complete Beginner's Guide 2026"
- **URL :** https://www.youtube.com/watch?v=42nz2FfKA9A
- **Score :** 4/10 · Gemini : non analysé (quota)
- **TL;DR :** Comparatif complet Skills vs MCP servers, coût caché en tokens des MCPs, quand utiliser quoi.
- **Micro-action :** Lire le guide textuel : https://agentsroom.dev/blog/skills-over-mcp-claude-code-tested

### 4. "How I Use Claude Code With Skills, MCP, Agents & Plugins"
- **URL :** https://www.youtube.com/watch?v=jzf7DQa2CAc
- **Score :** 3/10 · Gemini : non analysé
- **TL;DR :** Workflow complet d'un dev utilisant les 4 vecteurs d'extension Claude Code ensemble.

### 5. "Claude Code for Free? What's Real vs Hype (Checked 2026)" (5 déc)
- **URL :** https://www.youtube.com/watch?v=CufoWFcLvf4
- **Score :** 3/10
- **TL;DR :** Vérification des offres Claude Code gratuites en décembre 2026 — sépare réel vs clickbait.

---

## ⏭️ SKIP (mentions)

| Vidéo | Raison |
|---|---|
| ftPKtLoISPA — "Get MILLIONS of AI Tokens FREE" | Hype/clickbait + >14j |
| Rh-sELWGjOs — "10.1 Billion Tokens December" | Hype |
| rb8i-xEqeo0 — "Claude AI Full Course 2026" | >14j (21 nov) |
| hVRjUvjDQwE — "Claude Code Full Course (5h)" | Durée hors sweet-spot |
| IBb7DGuY5qs — "Claude out of the box is weakest" | ~240 jours |
| GMIWm5y90xA — "Code with Claude 2026 Keynote" | 221 jours |
| MuiIkA7uzzM — "5 New Rules for Prompting Claude 5" | 46 jours |

---

## 🔬 ANALYSE GEMINI

### 0jSE0NABcY8 — "Claude Code Snuck in 7 Updates in 2 Weeks" · Score 9/10

**Résumé exécutif :** Anthropic déplace ses efforts de l'assistant interactif vers des agents autonomes intégrés (Claude Code, Chrome, Slack, Mobile, SDK). La stratégie vise à transformer les outils de messagerie/code en couches d'exécution persistantes, adaptées aux workflows e-commerce complexes.

**Concepts clés :**
- [00:58] Claude Chrome Extension : intégration navigateur pour testing/debugging browser-based avec Claude Code
- [01:36] Claude Code dans Slack (Beta) : invocation depuis un thread, centralisation des discussions ingénierie
- [02:03] Skills Directory : partage d'organisation et standardisation des workflows packagés
- [02:31] Claude Code CLI Updates : sub-agents async, compaction rapide, nommage de sessions, usage stats
- [02:53] Claude Code Android (Research Preview) : lancer/surveiller des tâches depuis mobile
- [03:04] Agent SDK 1M tokens : fenêtre de contexte massive, sandboxing, TypeScript simplifié
- [04:52] Claude Code vs Cursor : Cursor = IDE-native ; Claude Code = agent omniprésent (browser, Slack, terminal, mobile)

**Patterns réutilisables pour Ivan :**
- Intégration Slack pour support/bugs PURESOLE : centraliser les signalements dans un canal Slack via agents Claude
- Workflow asynchrone mobile : lancer des tâches d'automatisation e-commerce depuis smartphone pendant les déplacements
- Boucles de feedback automatisées : agent teste une modif Shopify/webhook directement dans le navigateur et corrige en autonomie

> Analyses non disponibles pour H6KEjwICAn4 et 42nz2FfKA9A : quota Gemini free tier atteint (500 req/jour).

---

## 🛠️ SKILLS PROPOSÉS (1)

### shopify-webhook-debugger
- **Dossier :** `claude-weekly/2026-12-14/skills-proposed/shopify-webhook-debugger/SKILL.md`
- **Source :** analyse Gemini de 0jSE0NABcY8
- **Description :** Analyse les logs d'erreurs d'un webhook Shopify, reproduit le test dans un navigateur sandboxé, identifie le problème DOM/API et propose un patch validé.
- **Cas Ivan :** TempleTwins (fulfillment webhook) + PURESOLE (stock/commandes dropship)
- **⚠️ Revue manuelle requise — non déployé**

---

## 📡 NEWS ANTHROPIC (semaine)

### Modèles & Produits
- **Claude Fable 5.2 et Mythos 5.2** (9 nov) — modèles les plus performants pour travaux techniques. Fable 5.2 : HLE 74.2% (vs Opus 5.5 : 67.7%, GPT-6 : 57.2%). ~30% plus rapide, prix réduit. Conseil : Opus 5.5 pour usage courant, Fable 5.2 pour tâches longues/complexes.
- **Agent Skills → Agentic AI Foundation** (22 oct) — Anthropic a cédé le standard "Agent Skills" à une fondation ouverte. 70+ plateformes intégrées : ChatGPT, Cursor, GitHub Copilot, VS Code. Impact : skills Claude Code bientôt portables sur d'autres agents.

### Claude Code (3-11 déc) — Releases 2.1.336 à 2.1.346

| Version | Date | Changement clé |
|---|---|---|
| 2.1.336 | 3 déc | URL base cloud providers, `plugin validate`, date dernière ouverture artefacts |
| 2.1.337 | 4 déc | Skills en background, `/plugin install <git>` depuis terminal |
| 2.1.339 | 7 déc | **Nouvelle interface VS Code par défaut**, Remote Control + `/background` + `/fork` en Code Mode, Haiku 5.5 sur Bedrock/Vertex/Foundry |
| 2.1.340 | 8 déc | `lockedEffortLevel` managé, Google login Vertex, `mv` demande confirmation |
| 2.1.341 | 9 déc | `customHeadersHelper` pour passerelles, plus d'accès aux creds SSH/cloud par défaut |
| 2.1.345 | 10 déc | **Reprise workflows échoués**, Shift-clic sélection texte, Microsoft Entra ID, `/changelog` remplace `/release-notes` |
| 2.1.346 | 11 déc | `sandbox.allowNewRepositories`, `OTEL_LOG_SYSTEM_PROMPTS`, Linux sandbox via `bwrap`+`socat` |

**À noter pour Ivan :** `2.1.337` — `/plugin install <git-addr>` depuis terminal = installation d'un skill custom directement depuis son dépôt GitHub, sans UI.

### MCP Officiel
- **v2.8.0 publiée** (11 déc) — nouvelle release majeure
- **SDK TypeScript MCP → v2.5.0** (10 déc)
- **Correctif sécurité GHSA-hv7x-73r7-c6pf** (11 déc) — limite les octets lus dans une réponse du serveur `fetch` (serveurs custom à mettre à jour)

### Skills from MCP Servers (feature beta, 2.1.332 — 25 nov)
Désormais, un serveur MCP peut livrer ses propres skills à Claude Code. Configuration :
```
claude mcp add --transport http mon-serveur https://mcp.monserveur.com/mcp
# puis dans Claude Code :
/skills  # voir les skills disponibles du serveur
```
Le skill apparaît comme `server:skill-name` dans le menu slash. Protocole MCP ≥ 2026-07-28 requis.

---

## 🛒 SHOPIFY + CLAUDE (focus Ivan)

- **Shopify AI Toolkit** toujours actif — intégration Claude Code en 2 commandes slash
- **Shopify Canvas** (oct 2026) — constructeur de store par chat IA
- **Claude Commerce Agents blueprint** (sept 2026) — catalogue, panier, checkout via agent
- **Pattern MCP + Shopify** : toutes les automatisations sérieuses 2026 passent par MCP
- Cas d'usage validés : tagging produits à l'échelle, génération de contenu SEO, audits store, ops internes

---

## 💡 INSIGHT CROSS-SOURCES

**Pattern dominant cette semaine :** Claude Code évolue d'un outil de coding vers une couche d'exécution multi-plateforme (mobile, Slack, navigateur, SDK agents 1M tokens). Pour Ivan, cela signifie que les automatisations e-commerce peuvent désormais tourner en arrière-plan sans supervision constante — le solo founder devient "pilote d'agents" plutôt qu'exécutant.

---

## 📊 RÉSUMÉ EXÉCUTIF

| Métrique | Valeur |
|---|---|
| Must-watch | 0 |
| Nice | 5 |
| Skip | 7 |
| Analyses Gemini | 1/2 tentatives (quota free tier atteint) |
| Skills proposés | 1 (shopify-webhook-debugger) |
| Releases Claude Code | 7 (2.1.336 → 2.1.346) |
| Commits MCP officiels | 20 (11 déc 2026) |

---

*Généré automatiquement · veille-claude weekly · 2026-12-14*
