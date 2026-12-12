# Rôle `backup`

> **État : implémenté (à valider sur les VM).** Les tâches sont écrites ; `ansible-lint` (profil production) et `--syntax-check` passent, mais aucun déploiement réel n'a encore été exécuté sur les VM.

## Responsabilité
Mettre les sauvegardes **hors de vm-app**. L'application sauvegarde déjà sa base SQLite une fois par jour (`BACKUP_INTERVAL_HOURS=24`, rétention `BACKUP_RETENTION_DAYS`) dans `/data/backups`, c'est-à-dire sur le même disque que la base. Ce rôle copie ces fichiers vers vm-backup et gère leur rétention et leur restauration. Il est séparé de `nrclip_app` car il concerne deux machines (le play s'applique à `all`) et peut évoluer indépendamment de l'application.

Comportement prévu, **côté vm-backup** (`'backup' in group_names`) :
- utiliser l'utilisateur `nathan` déjà présent sur la VM (`backup_remote_user`) et créer le dossier `backup_remote_dir` (propriétaire `nathan`) ;
- autoriser la clé publique de vm-app (`authorized_key`) ;
- rétention : supprimer les fichiers `db_*.sqlite3` de plus de `backup_retention_days` jours.

**Côté vm-app** (`'app' in group_names`) :
- générer une clé SSH dédiée `backup_ssh_key_path` (ed25519) ;
- déployer le script `backup_script_path` (modèle Jinja2) qui exécute `rsync -a -e ssh <backup_source_dir>/ <user>@<IP-vm-backup>:<backup_remote_dir>/` ;
- planifier ce script avec `cron` (`backup_cron_hour`:`backup_cron_minute`) ;
- si `backup_verify_integrity` : contrôler chaque fichier copié avec `sqlite3 ... "PRAGMA integrity_check"` sur vm-backup.

`playbooks/backup.yml` (copie manuelle immédiate) et `playbooks/restore.yml` (restauration d'un fichier choisi avec `-e restore_backup_file=<fichier>` : arrêt des conteneurs, sauvegarde de l'état courant, remplacement de `/data/db.sqlite3`, suppression des fichiers `-wal`/`-shm`, redémarrage) s'appuient sur ce rôle.

## Variables
| Variable | Défaut | Rôle |
|---|---|---|
| `backup_retention_days` | `14` (`inventory/group_vars/all/vars.yml`) | rétention, côté application et côté vm-backup |
| `backup_remote_user` | `"{{ ansible_user }}"` (= `nathan`) | utilisateur de réception sur vm-backup |
| `backup_remote_dir` | `/srv/nrclip-backups` | dossier de destination |
| `backup_source_dir` | `/opt/nrclip/backups` | dossier source sur vm-app |
| `backup_file_pattern` | `db_*.sqlite3` | motif des fichiers (celui de l'application) |
| `backup_ssh_key_path` | `/home/<ansible_user>/.ssh/nrclip_backup_ed25519` | clé SSH vm-app → vm-backup |
| `backup_script_path` | `/usr/local/bin/nrclip-backup-push.sh` | script de copie |
| `backup_cron_hour` / `_minute` | `3` / `30` | planification |
| `backup_verify_integrity` | `true` | vérification SQLite après copie |
| `restore_backup_file` | *(obligatoire pour restore.yml)* | fichier à restaurer |

**Décision** : pas de compte dédié, on réutilise `nathan` (déjà créé par cloud-init, `sudo` sans mot de passe) pour limiter le nombre de comptes. La clé SSH de vm-app peut être restreinte dans `authorized_keys` (option `restrict`, commande forcée) si l'on veut limiter ce qu'elle peut faire.

**Implémentation** :
- clé SSH ed25519 générée **sur vm-app** (`openssh_keypair`, backend `ssh-keygen`), puis autorisée sur vm-backup par `authorized_key` en `delegate_to` (option `restrict`) : c'est ce qui règle l'ordre alors que le play s'applique à `all` ;
- clé d'hôte de vm-backup prise dans les faits Ansible (`ssh_host_pub_keys`, collectés par `setup` délégué) et écrite dans un `known_hosts` dédié : pas de `ssh-keyscan` ;
- le script `nrclip-backup-push.sh` (rsync, `PRAGMA integrity_check` sur vm-backup des seuls fichiers copiés, rétention par `find -mtime`, messages dans le journal : `journalctl -t nrclip-backup`) applique **aussi** la rétention de vm-backup, par SSH ; aucun cron n'est installé sur vm-backup ;
- `playbooks/backup.yml` : instantané `sqlite3 .backup` de la base vivante (`/var/lib/docker/volumes/nrclip_data/_data/db.sqlite3`, fichier `db_AAAAMMJJ_HHMMSS.sqlite3` en UTC), copie, vérification sur vm-backup ;
- `playbooks/restore.yml` : voir `tasks/restore.yml` (copie de sécurité `db.sqlite3.pre-restore-<horodatage>` dans le volume) ;
- variables ajoutées : `backup_remote_host`, `backup_known_hosts_path`, `backup_authorized_key_options`, `backup_db_path`, `backup_log_tag`.

## Dépendances
`common` (rsync, SSH, pare-feu) ; `nrclip_app` pour la présence du dossier source. Si vm-backup est injoignable, l'application continue de fonctionner et conserve ses propres sauvegardes locales ; la copie est simplement en échec (visible dans le journal cron).

## Exemple
```yaml
- name: Sauvegarde
  hosts: all
  roles:
    - backup
```

## Idempotence et tests prévus
`user`, `file`, `authorized_key`, `template`, `cron` sont déclaratifs (`changed=0` au 2ᵉ passage) ; `rsync` ne recopie que les fichiers nouveaux. Test : un fichier présent sur vm-app apparaît sur vm-backup, `PRAGMA integrity_check` renvoie `ok`, un fichier plus vieux que la rétention est supprimé, puis restauration d'une sauvegarde de test.
