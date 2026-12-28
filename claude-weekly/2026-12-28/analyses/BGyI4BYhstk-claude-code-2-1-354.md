## Résumé exécutif
Claude Code v2.1.354 intègre Opus/Sonnet 5.6 (1M tokens de contexte), le transfert de fichiers locaux vers des connecteurs, un ajustement d'effort rapide (`Shift+Up/Down`), et une sécurité renforcée (`sandbox.filesystem.ask`).

## Concepts clés avec timestamps
- [00:25] **Modèles 5.6 & 1M tokens** : Opus et Sonnet 5.6 deviennent les modèles par défaut avec une fenêtre de contexte d'un million de tokens.
- [00:41] **Transfert de fichiers locaux** : Possibilité d'envoyer des fichiers locaux aux connecteurs et de sauvegarder les fichiers entrants directement dans le dossier du projet.
- [00:55] **Ajustement d'effort `Shift+Up/Down`** : Raccourci clavier pour ajuster rapidement les niveaux d'effort sur les modèles récents.
- [01:06] **Sandbox Filesystem Ask** : Nouvelle configuration de sécurité pour verrouiller des chemins spécifiques et exiger une approbation explicite avant l'accès aux fichiers sensibles.
- [01:21] **Défilement horizontal en plein écran** : Support du défilement horizontal de la souris pour les tableaux larges et les blocs de code en mode plein écran.

## Code/prompts/commandes verbatim
- `Shift+Up` / `Shift+Down` : Ajustement rapide du niveau d'effort.
- `Ctrl+X` suivi de `=` ou `-` : Équivalent pour Apple Terminal.
- `sandbox.filesystem.ask` : Variable de configuration de sécurité pour restreindre l'accès aux chemins sensibles.
- `~/code/projects/connector-downloads` : Répertoire de destination par défaut pour les transferts de fichiers.

## Patterns réutilisables pour Ivan
- **Contexte étendu (1M tokens)** : Idéal pour charger des bases de code Shopify complètes, l'historique des commandes, ou des exports de catalogue produits volumineux sans saturer le contexte.
- **Sécurité sandbox** : Restreindre l'accès de l'IA aux fichiers de configuration sensibles (clés API Shopify, identifiants de base de données).

## Skill_potential
- **Skill** : `Shopify-Asset-Sync` — Un skill permettant de synchroniser automatiquement les assets e-commerce locaux avec les dossiers de téléchargement de connecteurs via les nouvelles capacités de transfert de fichiers.

## Score utilité 0-10 pour Ivan
**8/10** — Les fenêtres de contexte d'1 million de tokens et les transferts de fichiers locaux facilitent grandement la gestion de codebases e-commerce complexes et de scripts d'automatisation.
