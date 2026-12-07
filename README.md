# nrclip-infra — SAÉ5.02

Déploiement automatisé et sécurisé de **NRclip** avec Ansible : VM Linux, Docker, un worker par streamer, reverse proxy nginx en HTTPS, sauvegarde SQLite distante.

> État : **mise en place en cours** (structure du dépôt et inventaire d'exemple). Le README sera complété à chaque étape.

## Architecture cible

| Élément | Détail |
|---|---|
| Nœud de contrôle | WSL2 (Ubuntu) sur le PC Windows, qui héberge aussi les VM |
| VM-app | Linux, 4 vCPU, 8 Go RAM, 40 Go disque, Docker Engine |
| VM-backup | Linux, 1 vCPU, 1 Go RAM, 10 Go disque |
| Conteneurs sur VM-app | `nrclip-web`, `nrclip-worker-1`, `nrclip-worker-2`, `nrclip-nginx` |
| Réseau Docker | `infra_nrclip`, 192.168.200.0/24 (interne à VM-app) |

Adresses IP : **à renseigner** dans `inventory/hosts.yml` (valeurs actuelles fictives).

## Structure

```
ansible.cfg
inventory/
  hosts.yml                    # VM-app, VM-backup
  group_vars/all/
    vars.yml                   # variables non secrètes (liste des streamers, réseau, rétention)
    vault.example.yml          # exemple factice des secrets
    vault.yml                  # secrets réels, CHIFFRÉS (Ansible Vault)
playbooks/                     # deploy, backup, restore, teardown
roles/                         # common, docker, streamers, nrclip_app, reverse_proxy, backup
```

## Secrets

Les secrets (`twitch_client_id`, `twitch_client_secret`, `session_secret`) vivent dans `inventory/group_vars/all/vault.yml`, chiffré avec Ansible Vault.

```bash
cp inventory/group_vars/all/vault.example.yml inventory/group_vars/all/vault.yml
# remplacer les valeurs factices, puis :
ansible-vault encrypt inventory/group_vars/all/vault.yml
```

Le mot de passe du Vault n'est jamais versionné (voir `.gitignore`).

## Ajouter un streamer

Ajouter une entrée dans `streamers` (`inventory/group_vars/all/vars.yml`), puis relancer `deploy.yml`.

## À venir

Déploiement, sauvegarde, restauration, teardown, idempotence et recette seront documentés au fil des rôles.
