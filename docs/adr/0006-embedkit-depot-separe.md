# ADR 0006 — embedkit dans son propre dépôt, partagé avec Alrawi

Date : 10/12/2026. Statut : accepté pour macOS Intel ; Windows reste à vérifier (voir « Conséquences »).

## Contexte

La couche d'IA locale **embedkit** existait en trois copies qui avaient divergé.

- `shared/embedkit` (Rexo) : copie de celle de Rexo Studio, avec deux ajouts :
  - les tâches `upscale`, `restore` et `colorize` ;
  - ONNX Runtime sur le processeur seul (CoreML échoue sur l'iMac 2015).
- `vendor/embedkit` (Rexo Studio).
- `packages/embedkit` (Alrawi, le projet de BD animées du même porteur), qui avait gagné entre-temps :
  - un runtime llama.cpp et la tâche vision-langage (Qwen3-VL-2B) ;
  - la voix arabe et les voyelles de l'arabe.

Chaque correction devait être reportée à la main. Le porteur veut des modules d'IA, modèles de langage compris, partagés par toute la suite.

## Décision

- **embedkit a son propre dépôt public**, [kdev1966/embedkit](https://github.com/kdev1966/embedkit), qui réunit les trois copies. Il publie des versions : une roue et son `SHA256SUMS`.
- **Chaque application l'installe à une version publiée, vérifiée par son SHA-256.** Elle est inscrite à la fin de son `requirements.txt` et installée avec le reste, par `pip install --require-hashes --only-binary :all: -r`.
- `shared/embedkit` est retiré. Le code importe `embedkit` au lieu de `shared.embedkit` : `shared/ia`, `shared/vision`, `reveal/effacer.py` et les tests.
- **Modèles** : rien ne change pour Rexo. `~/.local/share/kdev-models/embedkit` (`KDEV_MODELS_DIR`) devient le dossier par défaut d'embedkit lui-même, et Alrawi y range désormais aussi les siens.
- Version 0.1.0 : `embedkit-0.1.0-py3-none-any.whl`, SHA-256 `b1a0f0b485e4853e5fb21b9da9469d8181af95b910d97db2f25b51ec3648b921`.

## Conséquences

- Les applications Rexo peuvent utiliser les tâches venues d'Alrawi : vision-langage (Qwen3-VL par `llama-mtmd-cli`, à installer à part), voix et voyelles de l'arabe.
- Changer embedkit passe par son dépôt, une nouvelle version, puis la mise à jour des lignes `embedkit` des `requirements.txt`.
- **Windows** : par décision du porteur (10/12/2026), on ne travaille pour le moment que sur Mac Intel.
  - Le changement a été vérifié sur le MacBook seulement : les tests des trois applications et de `shared/` passent, et les 19 modèles sont intacts.
  - La règle de l'ADR 0004 (« une fonction ne compte comme faite qu'après un essai sur le PC Windows ») est suspendue pour ce changement, jusqu'au retour au PC Windows.
  - embedkit 0.1.0 est une roue Python pure, mais il n'a pas été vérifié sous Windows.
- Rexo Studio garde sa copie (`vendor/embedkit`) pour l'instant. Il pourra passer à la version publiée de la même façon.
