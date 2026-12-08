# Rôle `common`

> **État : NON IMPLÉMENTÉ** (squelette `ansible-galaxy`). Ce document décrit le comportement **prévu** ; `tasks/main.yml` est encore vide. Les valeurs par défaut de `defaults/main.yml` sont des propositions pas encore consommées par des tâches.

## Responsabilité
Préparer **toutes** les VM (vm-app et vm-backup) avant tout le reste : c'est le socle commun. Il est séparé des autres rôles parce qu'il s'applique aux deux machines, alors que Docker, nginx et l'application ne concernent que vm-app.

Comportement prévu :
- fuseau horaire et paquets de base (`common_packages`) ;
- durcissement SSH : pas de mot de passe, pas de connexion root ;
- pare-feu UFW : tout est refusé en entrée sauf SSH (22) et les ports listés dans `common_ufw_extra_tcp_ports` ;
- l'utilisateur `nathan`, sa clé `~/.ssh/nrclip_ed25519` et le `sudo` sans mot de passe existent déjà (créés à l'installation des VM, voir « Prérequis des VM » du README principal) : le rôle **vérifie** ces points mais ne les recrée pas.

## Variables
| Variable | Défaut | Rôle |
|---|---|---|
| `common_timezone` | `Europe/Paris` | fuseau horaire |
| `common_packages` | `ca-certificates, curl, git, rsync, sqlite3, ufw` | paquets de base |
| `common_ssh_permit_password_auth` | `false` | authentification SSH par mot de passe |
| `common_ssh_permit_root_login` | `false` | connexion SSH en root |
| `common_ufw_enabled` | `true` | activer UFW |
| `common_ufw_allowed_tcp_ports` | `[22]` | ports toujours ouverts |
| `common_ufw_extra_tcp_ports` | `[]` (surchargé à `[80, 443]` pour le groupe `app` dans `inventory/group_vars/app.yml`) | ports supplémentaires |

## Dépendances
Aucune (premier rôle exécuté, sur le groupe `all`).

## Exemple
```yaml
- name: Préparation des machines
  hosts: all
  roles:
    - common
```

## Idempotence et tests prévus
Modules déclaratifs (`apt`, `timezone`, `lineinfile`/`template` + handler de rechargement SSH, `ufw`) : un 2ᵉ passage doit afficher `changed=0`. Test : `ufw status` et `sshd -T` sur les deux VM.

## Point d'attention
Docker publie ses ports en contournant UFW (règles iptables propres à Docker) : UFW ne suffit donc pas à protéger les conteneurs, d'où la publication de `nrclip-web` sur `127.0.0.1` uniquement (voir rôle `nrclip_app`).
