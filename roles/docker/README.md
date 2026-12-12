# Rôle `docker`

> **État : implémenté (à valider sur les VM).** Les tâches sont écrites ; `ansible-lint` (profil production) et `--syntax-check` passent, mais aucun déploiement réel n'a encore été exécuté sur les VM.

## Responsabilité
Installer Docker Engine et le plugin Compose depuis le **dépôt APT officiel de Docker** sur vm-app (le rôle n'est appliqué qu'au groupe `app`). Il est séparé de `nrclip_app` pour que l'installation de la plateforme (rarement modifiée) soit indépendante du déploiement de l'application (modifié à chaque évolution).

Comportement prévu :
- ajout de la clé GPG et du dépôt Docker, installation des paquets de `docker_packages` ;
- `python3-docker` : requis par les modules `community.docker` utilisés par `nrclip_app` et `reverse_proxy` ;
- `/etc/docker/daemon.json` : rotation des journaux et serveurs DNS publics (même choix que l'application d'origine, qui avait des échecs de résolution de `api.twitch.tv`) ; redémarrage de Docker par un *handler* seulement si le fichier change ;
- ajout de l'utilisateur de `docker_users` au groupe `docker`.

## Variables
| Variable | Défaut | Rôle |
|---|---|---|
| `docker_apt_repo_url` | `https://download.docker.com/linux/ubuntu` | dépôt APT |
| `docker_packages` | `docker-ce, docker-ce-cli, containerd.io, docker-buildx-plugin, docker-compose-plugin, python3-docker` | paquets |
| `docker_users` | `["{{ ansible_user }}"]` | utilisateurs du groupe docker |
| `docker_log_max_size` / `docker_log_max_file` | `10m` / `3` | rotation des journaux |
| `docker_dns_servers` | `1.1.1.1, 8.8.8.8` | DNS des conteneurs |

Le réseau Docker du projet (`docker_network_name`, `docker_network_subnet`) est défini dans `inventory/group_vars/all/vars.yml` ; il est créé par `nrclip_app`.

**Implémentation** : dépôt déclaré avec `deb822_repository` (`apt_repository` est déprécié ; le module exige `python3-debian`, installé par le rôle), clé dans `/etc/apt/keyrings/docker.asc`, architecture déduite d'`ansible_architecture`. Le handler de redémarrage est appliqué tout de suite (`meta: flush_handlers`) avant les rôles suivants.

## Dépendances
`common` (paquets de base, `ca-certificates`, `curl`).

## Exemple
```yaml
- name: Docker sur vm-app
  hosts: app
  roles:
    - docker
```

## Idempotence et tests prévus
`apt_key`/`apt_repository` (ou `deb822_repository`) + `apt` + `template` du `daemon.json` : 2ᵉ passage à `changed=0`. Test : `docker info`, `docker compose version`.
