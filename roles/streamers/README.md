# Rôle `streamers`

> **État : implémenté (à valider sur les VM).** Les tâches sont écrites ; `ansible-lint` (profil production) et `--syntax-check` passent, mais aucun déploiement réel n'a encore été exécuté sur les VM.

## Responsabilité
Traiter la variable `streamers` (`inventory/group_vars/all/vars.yml`) : **une entrée = un worker**. Le rôle sépare la logique « pilotée par les données » (boucle, validation, nettoyage) du déploiement fixe de l'application (`nrclip_app`). Ajouter un streamer ne demande donc **aucune modification de tâche**, seulement une ligne dans la variable.

Comportement prévu :
1. **valider** chaque entrée (`name` conforme à `streamers_name_regex`, `channel` non vide, pas de doublon) avec `assert` : le déploiement s'arrête avant toute modification si la variable est invalide ;
2. créer `{{ streamers_base_dir }}/<name>/` et y générer `monitored_channels.json` (`{"channels": ["<channel>"]}`) : ce fichier sera monté dans le conteneur `nrclip-worker-<name>` sur `/data/monitored_channels.json` pour que **chaque worker ne surveille que sa chaîne** ;
3. si `streamers_remove_orphans` est vrai : supprimer le conteneur et le dossier des streamers retirés de la liste.

> Pourquoi ce fichier ? Dans l'application, le worker lit sa liste de chaînes dans `/data/monitored_channels.json` (initialisé depuis `CHANNEL_NAMES` seulement s'il n'existe pas ; `shared/shared/config.py` du dépôt `highlyo`, fonction `load_monitored_channels`). Tous les workers partageant le même volume `/data`, sans ce fichier propre à chaque worker ils surveilleraient tous la même liste. **Décision** : la liste des streamers est gérée **uniquement** par la variable Ansible `streamers` (source de vérité) ; la page `/admin` de l'application ne sert plus à ajouter ou retirer des chaînes surveillées. Le fichier propre à chaque worker garantit qu'un worker ne surveille que sa chaîne, même si plusieurs workers partagent le volume `/data`.

## Variables
| Variable | Défaut | Rôle |
|---|---|---|
| `streamers` | voir `inventory/group_vars/all/vars.yml` | liste `{name, channel}` |
| `streamers_base_dir` | `/opt/nrclip/streamers` | dossier de configuration des workers |
| `streamers_name_regex` | `^[a-z0-9][a-z0-9_-]*$` | format autorisé pour `name` |
| `streamers_remove_orphans` | `true` | supprimer les workers retirés de la liste |

**Implémentation** : `monitored_channels.json` est écrit **en place** (`unsafe_writes`) car il est monté seul dans le conteneur : un remplacement atomique changerait d'inode et le conteneur en cours ne verrait pas la modification. Les orphelins sont repérés avec `docker_host_info` (filtre sur le préfixe `nrclip-worker-`) ; l'étape est ignorée si Docker n'est pas encore installé. Variable ajoutée : `streamers_worker_prefix`.

## Dépendances
`docker` (pour supprimer d'éventuels conteneurs orphelins). Les conteneurs eux-mêmes sont créés par `nrclip_app`, qui lit les fichiers préparés ici : c'est pourquoi `streamers` passe **avant** `nrclip_app` dans `playbooks/deploy.yml`.

## Exemple
```yaml
streamers:
  - name: anyme          # conteneur nrclip-worker-anyme
    channel: anyme023    # login Twitch d'Anyme
```

## Idempotence et tests prévus
`file` + `copy` (contenu JSON constant) : `changed=0` au 2ᵉ passage. Test : échec attendu avec un `name` invalide ou en double.
