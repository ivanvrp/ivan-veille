# Claude Weekly — 2026-11-30
*Routine veille-claude weekly · Focus Claude / Claude Code / Skills / MCP*

---

## 🔥 MUST-WATCH (3 vidéos)

### 1. Claude Skills over MCP: Tools Get Workflows, But Check the Rollout
- **URL:** https://www.youtube.com/watch?v=9H3d_uWeAeE
- **Date:** ~26 Nov 2026 (< 7j) · **Score veille:** 7/10 · **Gemini score Ivan:** 9/10
- **TL;DR:** Anthropic passe en bêta publique "Skills Over MCP" : un serveur peut désormais livrer à Claude des outils + guidance de workflow + elicitation (confirmation d'actions critiques) + Long Jobs.
- **Pourquoi Ivan:** Pattern directement applicable à TempleTwins/PURESOLE — workflows guidés pour Shopify, confirmation avant actions coûteuses, analyse en arrière-plan.
- **Skill proposé:** `shopify-workflow-manager` + `ecom-data-analyst`
- **Accès:** Plan Pro, Max ou Ultra + Claude Code v2.1.331+

---

### 2. This Experimental Feature Is Claude Code's BIGGEST Upgrade of 2026
- **URL:** https://www.youtube.com/watch?v=IyuUR51Mu4I
- **Date:** 18 Nov 2026 (< 14j) · **Score veille:** 7/10 · **Gemini score Ivan:** 9/10
- **TL;DR:** "Code Mode" expérimental : Claude écrit un programme JavaScript REPL qui exécute tous les appels d'outils en parallèle → -71% tokens lus, sessions 2h en arrière-plan, contexte qui se pollue beaucoup moins vite.
- **Pourquoi Ivan:** Réduction de ~71% des coûts API, sessions longues pour analyses Shopify volumineux, travail en arrière-plan sans interruption.
- **Activation:**
  ```json
  { "env": { "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1" } }
  ```
  dans `~/.claude/settings.json` (Claude Code v2.1.323+, terminal uniquement pour l'instant)
- **Skill proposé:** Aucun skill spécifique, mais activation immédiate recommandée

---

### 3. Anthropic Just Released the New Rules of Claude Code
- **URL:** https://www.youtube.com/watch?v=8Pg6G5h05hk
- **Date:** 17 Nov 2026 (< 14j) · **Score veille:** 7/10 · **Gemini score Ivan:** 9/10
- **TL;DR:** Avec Opus 5.5+, le CLAUDE.md doit changer radicalement : exit les "IMPORTANT: always use X", place aux infos business que Claude ne peut pas déduire. Auto mode, /doctor prompt-audit, hard_deny rules, Cloud Sessions.
- **Pourquoi Ivan:** Sécuriser ses projets Shopify contre fuites de clés API + nouveaux patterns coordinateur/thread (Fable 5.2 + Opus 5.5) pour gestion de projets entiers.
- **Commandes clés:**
  - `/doctor prompt-audit` → audit CLAUDE.md vs modèle actuel
  - `/auto-mode-setup` → génère la config settings.json auto mode
  - `/sandbox` → session isolée pour tâches risquées
- **Skills proposés:** `ecom-security-audit` + `ai-marketing-project-manager`

---

## 👍 NICE-TO-WATCH (5 vidéos)

| # | Titre | URL | Date | Score |
|---|-------|-----|------|-------|
| 1 | FULL Claude Code Course for Beginners in 2026! | https://www.youtube.com/watch?v=FaF__CALVzE | 23 Nov 2026 | 5/10 |
| 2 | Claude Code & Claude AI Full Course 2026 (No Coding Needed) | https://www.youtube.com/watch?v=hVRjUvjDQwE | ~Nov 2026 | 4/10 |
| 3 | Claude AI Full Course 2026 | https://www.youtube.com/watch?v=rb8i-xEqeo0 | 21 Nov 2026 | 4/10 |
| 4 | Claude Skills Now Ship Inside MCP Servers (Shorts) | https://www.youtube.com/shorts/vcv0KQIQNL0 | ~27 Nov 2026 | 5/10 |
| 5 | "Skills Can't Replace MCPs" — Let's Test That LIVE | https://www.youtube.com/watch?v=59bNDvG6bqg | ~Nov 2026 | 5/10 |

---

## ⏭️ SKIP

| Titre | Raison |
|-------|--------|
| Get MILLIONS of AI Tokens for FREE Every Month 🤯 | Clickbait, hors focus |
| Watch This If You're Just Learning Claude Code in 2026 | +153 jours, trop ancien |
| Claude Code Skills vs MCPs: Complete Beginner's Guide 2026 | Probablement ancien (> 14j) |

---

## 📰 ACTUALITÉS CLAUDE / ANTHROPIC (semaine du 17–30 Nov 2026)

### Claude Code Releases

| Version | Date | Points clés |
|---------|------|-------------|
| **2.1.332** | 25 Nov | ⭐ **Skills from MCP servers (beta)** — apparaissent en `server:skill` dans le menu `/` · `PreSkillShellCommand` hook · Cyber Verification Program · `easel` disponible sur macOS/Linux |
| **2.1.331** | 23 Nov | Code Mode sur Bedrock/Agent Platform/Foundry · `oidc.groups_jsonpath` · Plugin `optionalDependencies` · Note : à partir du 30 Nov, marketplaces dans `extraKnownMarketplaces` auto-update |
| **2.1.330** | 20 Nov | ⭐ **easel** : mod built-in pour charts (Pro/Max/Team/Enterprise, macOS/Linux) · Sign-in Enterprise Admin Console · Scheduled tasks jusqu'à 30 jours (au lieu de 7) |
| **2.1.329** | 19 Nov | `/tasks` : affiche scheduled tasks + /loop wakeups + forks · Code Mode + OpenTelemetry |
| **2.1.328** | 19 Nov | Auto mode pour Opus 4.6 et Sonnet 4.6 sur Bedrock/Cloud · `"onFailure": "block"` pour hooks mcp_tool |
| **2.1.327** | 17 Nov | `claude mcp add-json` depuis stdin · `/status` liste fichiers cassés · `/tui classic` |

### Anthropic Corporate

- **IPO Anthropic** (18-20 Nov 2026) : Clôture de l'IPO à **$83/action**, 1,127 milliards de parts Class A, exercice complet de l'option underwriters. L'entreprise est valorisée ~$1,5T.

### MCP Ecosystem

- **MCP servers v2.6.0** (27 Nov 2026) : Release majeure + correctifs de sécurité (6 CVEs) sur git server, fetch server, memory server.
- **Skills over MCP public beta** (24 Nov 2026) : Annonce officielle Anthropic — un serveur peut désormais livrer ses propres skills à Claude Code. Requiert v2.1.331+, plan éligible, login Anthropic direct, et support protocole 2026-07-28.

### Shopify × Claude (pertinent pour Ivan)

- **Shopify AI Toolkit** (depuis avril 2026) : MCP server open source connectant Claude Code directement à l'Admin API Shopify + GraphQL schemas + documentation dev. Standard 2026 pour toute automation sérieuse.
- Pattern dominant 2026 : Claude Code + Shopify MCP → lecture/écriture directe sur le store (fini les CSV collés dans le chat).
- ⚠️ Toujours tester sur dev store avant production.

---

## 🚀 SKILLS PROPOSÉS (4 skills)

> **Rappel : ces skills ne sont PAS déployés automatiquement. Ivan review manuellement avant tout déploiement.**

| # | Skill | Source vidéo | Effort | Impact estimé |
|---|-------|--------------|--------|---------------|
| 1 | `shopify-workflow-manager` | 9H3d_uWeAeE | 3-5h | ⭐⭐⭐⭐⭐ |
| 2 | `ecom-data-analyst` | 9H3d_uWeAeE | 2-3h | ⭐⭐⭐⭐ |
| 3 | `ecom-security-audit` | 8Pg6G5h05hk | 1-2h | ⭐⭐⭐⭐ |
| 4 | `ai-marketing-project-manager` | 8Pg6G5h05hk | 3-4h | ⭐⭐⭐⭐⭐ |

Fichiers détaillés : `claude-weekly/2026-11-30/skills-proposed/`

---

## 💡 INSIGHT CROSS-VIDÉOS

**Le pattern récurrent de cette semaine : Skills over MCP + Code Mode = Claude devient un vrai chef de projet autonome.**

La combinaison `Skills over MCP` (guidance structurée) + `Code Mode` (exécution parallèle / -71% tokens) + `Auto mode` (sécurité configurable) marque un pivot majeur : Claude Code passe du "copilote qui exécute des commandes" à un **agent autonome qui gère des workflows complets, confirme les actions critiques, et travaille en arrière-plan**. Pour Ivan, cela signifie que TempleTwins et PURESOLE peuvent être pilotés avec bien moins d'intervention manuelle dès maintenant — à condition de bien configurer les guardrails (hard_deny, settings.json, /doctor prompt-audit).

**Micro-action immédiate :** Activer Code Mode dans `~/.claude/settings.json` + lancer `/doctor prompt-audit` sur tous les CLAUDE.md existants.

---

## 📊 STATS DE COLLECTE

- Sources analysées : 7 (anthropic.com, code.claude.com, github MCP, YouTube search ×3, Shopify community)
- Vidéos candidates : 12
- Must-watch : 3 · Nice : 5 · Skip : 3 · Hors-scope : 1
- Analyses Gemini : 3 sur 3 tentatives réussies (1 échec sur FaF__CALVzE)
- Skills proposés : 4
- Sources bloquées : YouTube direct, dev.to, Reddit (non autorisés dans la session)

---

*Généré par veille-claude-weekly · 2026-11-30*
