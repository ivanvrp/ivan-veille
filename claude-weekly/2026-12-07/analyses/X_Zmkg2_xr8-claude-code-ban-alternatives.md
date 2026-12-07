# Analyse Gemini — X_Zmkg2_xr8 — Where to move after a Claude Code ban

**URL** : https://www.youtube.com/watch?v=X_Zmkg2_xr8
**Date** : ~30 novembre 2026
**Durée** : ~10 min

## Résumé exécutif (3 lignes max)
- Après le blocage de ses comptes Claude par Anthropic, l'auteur explore des alternatives (Kimi, GPT Codex, Antigravity/Google).
- Il met en place un pont VPS/SSH + Synchthing pour continuer d'exploiter Claude en arrière-plan tout en adoptant Antigravity pour sa flexibilité multimodale.
- Pattern hybride : agent rapide (Antigravity/Gemini) pour l'exécution quotidienne + Claude sur VPS pour les tâches d'architecture complexes.

## Concepts clés avec timestamps
- [00:00] Ban des comptes Claude : Perte de deux vieux comptes après 43.6B tokens consommés.
- [00:46] Kimi Code / Kimi Max : Première alternative testée, clone CLI/App proche de Claude, mais limites de consommation trop strictes en batch.
- [04:27] GPT Codex CLI : Alternative OpenAI, intelligence puissante mais trop lente (mode reasoning xhigh).
- [05:36] Nova Syndicat / Veille : Canal Telegram et site de veille sur les agents et LLMs.
- [06:00] Antigravity / Google Ultra : Nouvelle IDE majeure adoptée, combinant Gemini 4 Hydrogen/Neon, offrant la "magie" de Claude sans blocage régional strict.
- [09:18] Hybride Claude sur VPS : Utilisation conjointe d'Antigravity en local et de Claude sur un VPS distant via SSH + Syncthing.

## Code/prompts/commandes verbatim
```bash
codex -m gpt-6.2-astra -c model_reasoning_effort=xhigh
ssh -F .ssh/config claude-vps "cd /home/claude/Projects/ClaudeMAX/novasyndicate && claude -p "
```

## Patterns réutilisables pour Ivan
1. Séparation des actifs et de l'agent : Conserver CLAUDE.md, historique sessions et skills localement, indépendamment de l'outil CLI.
2. Double-run hybride : agent principal rapide en exécution quotidienne, Claude VPS pour validation complexe.
3. Proxy simple + IP dédiée plutôt que VPN/VPS résidentiels onéreux.

## Skill_potential
```markdown
name: vps-bridge-sync
description: Synchronise un dossier de projet local vers un VPS via Syncthing et exécute Claude CLI en mode non-interactif via SSH (-p).
input:
  - project_path: string
  - prompt: string
output:
  - status: "success | error"
  - artifacts: list
```

## Score utilité 0-10 pour Ivan
**9/10** : Directement applicable pour un solo founder e-commerce dépendant de l'automatisation par agents.
