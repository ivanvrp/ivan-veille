# Claude Weekly — 2026-12-07

> **Focus** : Claude / Claude Code / Skills / MCP  
> **Période** : 23 nov – 7 déc 2026  
> **Sources scannées** : 14 · **Must-watch** : 1 · **Nice** : 2 · **Skip** : 4  
> **Gemini analyses** : 2/3 (1 échec) · **Skills proposés** : 2  

---

## 🔥 Must-Watch

### 1. [Where to move after a Claude Code ban — my story: Kimi, Codex, Antigravity](https://www.youtube.com/watch?v=X_Zmkg2_xr8)
- 📅 30 novembre 2026 · ⏱ ~10 min · Score : **8/10** · Gemini : **9/10**
- 💡 **TL;DR** : Après le ban de 2 comptes Claude (43.6B tokens), l'auteur détaille son migration vers Antigravity (Gemini 4) + pattern hybride VPS/SSH pour garder Claude en arrière-plan.
- 🎯 **Micro-action Ivan** : Préparer maintenant un `CLAUDE.md` + dossier skills auto-suffisant stocké localement — si ban = redémarrage en <30min sur autre machine ou VPS.
- ⚡ **Pattern clé** : Double setup = Antigravity local (tâches rapides) + Claude sur VPS via SSH (batch long, architecture). Budget ~$5-10/mois VPS.
- 🔧 **Skill proposé** : `vps-bridge-sync` (voir Phase 4)

---

## 👍 Nice to Watch

### 2. [Claude Code's New Code Mode, Explained](https://www.youtube.com/shorts/bWZ7tZVvo5Q)
- 📅 ~26 novembre 2026 · ⏱ ~1 min (Short) · Score : **5/10** · Gemini : **8/10**
- 💡 **TL;DR** : `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` regroupe tous les appels d'outils en un seul script — seul le résultat final revient dans le contexte.
- 🎯 **Micro-action** : Tester sur une session de dev Shopify longue pour mesurer la réduction du contexte consommé.
- 🔧 **Skill proposé** : `claude-code-experimental-mode` (voir Phase 4)

### 3. [Claude Code & Claude AI Full Course 2026 (No Coding Needed)](https://www.youtube.com/watch?v=hVRjUvjDQwE)
- 📅 Novembre 2026 · Score : **3/10** · Gemini : ❌ échec analyse
- 💡 **TL;DR** : Cours complet débutant Claude Code, sans code, incluant connectors et agents.
- 🎯 À regarder en background pour onboarder un collaborateur.

---

## 📰 Annonces & Changelogs

### 🚀 Claude Fable 5.2 & Mythos 5.2 — 9 novembre 2026 ⭐ MAJEUR
**URL** : https://www.anthropic.com/claude-fable-and-mythos-5-2

- Modèles Anthropic les plus performants pour le code, le raisonnement et la vision
- **+30% plus rapide** que Fable 5.1 · Pricing : $8/$40 par million de tokens (entrée/sortie)
- Mode rapide (×2.5) : $16/$80 · API ID : `claude-fable-5-2`
- Fable 5.2 = accessible à tous · Mythos 5.2 = reserved cybersécurité/biomédical vérifié
- 55% de blocages en moins vs Fable 5.1 — utile pour les tâches e-com complexes
- **Ivan** : Envisager migration des agents batch vers Fable 5.2 (vitesse +30%)

### ⚡ Skills over MCP — Public Beta (v2.1.332, 24 nov 2026)
**Docs** : https://code.claude.com/docs/en/changelog

- Les serveurs MCP peuvent désormais publier leurs propres skills vers Claude Code
- Skills apparaissent dans le menu `/` sous `server:skill`
- Activation : Claude Code ≥ v2.1.331, plans Pro/Max/Ultra (Team via admin)
- Sécurité : un hook `PreSkillShellCommand` peut filtrer les skills entrants
- **Ivan** : Pattern "un MCP par système externe + skills fins dessus" = idéal pour connecter Shopify/Meta Ads/analytics en skills directement actionables

### 📦 Claude Code v2.1.334–337 — 1-4 décembre 2026

| Version | Date | Changement clé |
|---------|------|----------------|
| 2.1.337 | 4 déc | Plugin install via Git URL · Background skills · Boutons mod avec images |
| 2.1.336 | 3 déc | Managed settings Enterprise · `claude mcp add --web` limité |
| 2.1.335 | 3 déc | `claude mcp add --web` → connecte un MCP distant à claude.ai · Hook `Interrupt` · Tab completion `/model` |
| 2.1.334 | 1er déc | Recherche dans `/model` · `REVIEW.md` par dossier pour `/code-review` · 201 bug fixes |

**Ivan** : `claude mcp add --web` = ajouter des MCPs depuis le terminal sans configuration YAML → accélérer l'onboarding des MCPs e-com.

### 🔗 MCP v2.7.0 — 5 décembre 2026
**Repo** : https://github.com/modelcontextprotocol/servers

- Release majeure : CalVer Python 2026.12.5 · Correctifs sécurité cross-spawn + minimatch
- 7 CVEs git corrigés (GHSA-xg98-h8vw-5545, GHSA-vv37-2wgg-9rq6, etc.)
- **Ivan** : Mettre à jour les serveurs MCP locaux après cette release sécurité

### 💼 IPO Anthropic — Clôturé 20 novembre 2026
- 1.127 milliard d'actions classe A à **83$/action** · Option de surallocation intégralement exercée
- Capitalisation au moment de la clôture : ~$1.5T
- Impact futur : accès API stabilisé, investissements produit accrus

---

## 🛠 Skills Proposés (2)

### 1. `claude-code-experimental-mode`
**Source** : https://www.youtube.com/shorts/bWZ7tZVvo5Q (Gemini 8/10)  
**Résumé** : Active `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` automatiquement pour les sessions de dev longues — réduit la consommation de contexte en regroupant les appels d'outils en un script unique.  
**Fichier** : `claude-weekly/2026-12-07/skills-proposed/claude-code-experimental-mode/SKILL.md`

### 2. `vps-bridge-sync`
**Source** : https://www.youtube.com/watch?v=X_Zmkg2_xr8 (Gemini 9/10)  
**Résumé** : Synchronise un projet local vers un VPS via Syncthing + exécute Claude CLI en SSH non-interactif — fallback si compte local limité, et pattern batch pour agents long-running.  
**Fichier** : `claude-weekly/2026-12-07/skills-proposed/vps-bridge-sync/SKILL.md`

> ⚠️ Ces skills sont des propositions — Ivan review et valide manuellement avant tout déploiement.

---

## 🔎 Skip

| URL | Raison |
|-----|--------|
| https://www.youtube.com/watch?v=wSYqwfd5mV0 | >14 jours (Nov 15) |
| https://www.youtube.com/watch?v=lSlWsPWHp1w | >14 jours (Nov 15) |
| https://www.youtube.com/watch?v=w96JsRJ6ffM | Japonais (hors fr/en) |
| https://www.youtube.com/watch?v=42nz2FfKA9A | Janvier 2026 (trop ancien) |

---

## 💡 Insight cross-sources

> Les releases de décembre 2026 convergent vers un même paradigme : **Skills over MCP comme couche d'abstraction principale** — plus besoin d'écrire du code d'intégration custom, chaque système externe (Shopify, Meta Ads, analytics) expose ses opérations comme skills directement actionables par Claude Code depuis n'importe quel projet.

---

*Généré par veille-claude-weekly · 2026-12-07*
