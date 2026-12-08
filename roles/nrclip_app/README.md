# Rôle `nrclip_app`

> **État : NON IMPLÉMENTÉ** (squelette `ansible-galaxy`). Ce document décrit le comportement **prévu** ; `tasks/main.yml` est encore vide. Les valeurs par défaut de `defaults/main.yml` sont des propositions pas encore consommées par des tâches.

## Responsabilité
Déployer l'application NRclip sur vm-app : le **code** (dépôt privé `Nathanrebourg/highlyo`), sa **configuration** (`.env`), le **réseau** et les **volumes** Docker, puis les conteneurs `nrclip-web` et `nrclip-worker-<name>` (un par streamer).

Comportement prévu :
1. créer les dossiers (`nrclip_app_base_dir` et sous-dossiers `backups`, `vods`, `assets`, `videos`) ;
2. cloner `nrclip_app_repo_url` à la version `nrclip_app_repo_version` avec une clé de déploiement en lecture seule stockée dans le Vault ;
3. générer `.env` depuis un modèle Jinja2 (`templates/env.j2`), droits `0600`, avec les secrets du Vault : `twitch_client_id`, `twitch_client_secret`, `session_secret` ; une tâche `no_log: true` évite d'afficher ces valeurs ;
4. créer le réseau `{{ docker_network_name }}` (`{{ docker_network_subnet }}`) et le volume `nrclip_data` ;
5. construire les images `web` et `worker` à partir des Dockerfile du dépôt (`web/Dockerfile`, `worker/Dockerfile`) ;
6. démarrer un conteneur `nrclip-worker-<name>` par entrée de `streamers` (volume `nrclip_data` sur `/data`, `./backups` sur `/data/backups`, `monitored_channels.json` du streamer sur `/data/monitored_channels.json`) ;
7. démarrer `nrclip-web` (port 8000 publié sur `127.0.0.1` seulement ; seul nginx est exposé) ;
8. vérifier que `http://127.0.0.1:8000` répond (module `uri`, avec réessais).

Différences voulues avec le `docker-compose.yml` d'origine : chemins Linux (l'original monte `C:/Users/natha/Videos/NRCLIP`), un worker par streamer au lieu d'un worker unique multi-chaînes, limites de mémoire réduites pour tenir dans 8 Go, port web lié à `127.0.0.1`.

## Variables
| Variable | Défaut | Rôle |
|---|---|---|
| `nrclip_app_base_dir` | `/opt/nrclip` | racine sur vm-app |
| `nrclip_app_repo_url` | `git@github.com:Nathanrebourg/highlyo.git` | dépôt privé de l'application |
| `nrclip_app_repo_version` | `main` | branche ou tag à déployer |
| `nrclip_app_data_volume` | `nrclip_data` | volume de `/data` (SQLite, clips) |
| `nrclip_app_web_container` / `_web_port` / `_web_bind` | `nrclip-web` / `8000` / `127.0.0.1` | conteneur web |
| `nrclip_app_worker_prefix` | `nrclip-worker` | préfixe des workers |
| `nrclip_app_web_memory` / `_web_cpus` | `2g` / `1.5` | limites du web |
| `nrclip_app_worker_memory` / `_worker_cpus` | `1500m` / `1.0` | limites d'**un** worker |
| `nrclip_app_music_removal_enabled` | `false` | Demucs (suppression de musique) |
| `nrclip_app_semantic_vod_selection_enabled` | `false` | Whisper sur VOD entières |
| `nrclip_app_replay_enabled` | `false` | rediffusions complètes |
| `nrclip_app_titles_v2_enabled` | `false` | titres via Ollama (absent de la VM) |
| `nrclip_app_backup_interval_hours` | `24` | fréquence des sauvegardes SQLite de l'application |

Variables du projet utilisées : `streamers`, `docker_network_name`, `docker_network_subnet`, `backup_retention_days`. Secrets (Vault) : `twitch_client_id`, `twitch_client_secret`, `session_secret`.

**Décisions validées** :
- accès au dépôt privé : **clé de déploiement en lecture seule** (`nrclip_deploy_key` dans le Vault, modèle dans `examples/vault.example.yml`), écrite sur vm-app dans `nrclip_app_deploy_key_path` (droits `0600`, tâche `no_log: true`) ;
- **profil de démonstration** : toutes les fonctions non essentielles sont désactivées pour économiser la RAM (Demucs, Whisper sur VOD entières, rediffusions complètes, titres Ollama, shorts des clips viewers, montages VOD automatiques, upload YouTube) ;
- **limites** : web 2 Go / 1,5 CPU, chaque worker 1,5 Go / 1 CPU.

## Dépendances
`docker` (moteur + SDK Python) et `streamers` (fichiers de configuration des workers). Dépendance applicative : le web et les workers partagent le volume `nrclip_data` (une seule base SQLite).

## Exemple
```yaml
- name: Déploiement de NRclip
  hosts: app
  roles:
    - docker
    - streamers
    - nrclip_app
```

## Idempotence et tests prévus
`git` (pas de changement si la version est la même), `template` du `.env`, `community.docker.*` (réseau, volume, image, conteneur) : un conteneur n'est recréé que si sa définition change (handler pour le redémarrage). Tests : `docker ps` (N workers + 1 web), réponse HTTP du web, base `/data/db.sqlite3` présente.
