# nrclip-infra — SAÉ 5.02

Déploiement **automatisé et sécurisé** de **NRclip** avec **Ansible** : deux VM Ubuntu Server, Docker, un conteneur *worker* par streamer, un reverse proxy nginx en HTTPS et une sauvegarde SQLite copiée sur une seconde machine.

> **État au 12 décembre 2026 : infrastructure prête, rôles et playbooks implémentés, à valider sur les VM.** Les VM existent et Ansible s'y connecte (voir [Prérequis des VM](#prérequis-des-vm)). Les **six rôles et les quatre playbooks sont implémentés** ; `ansible-lint` (profil production) et `--syntax-check` passent, mais **aucun déploiement réel** n'a encore été exécuté sur les VM (voir [Implémentation](#implémentation)). Les décisions de conception validées sont indiquées « **décision validée** ».

## Sommaire
1. [Présentation, besoin et problématique](#1-présentation-besoin-et-problématique)
2. [Périmètre](#2-périmètre)
3. [Architecture](#3-architecture)
   - [Prérequis des VM](#prérequis-des-vm)
   - [Accès distant Tailscale](#accès-distant-tailscale)
4. [Automatisation Ansible](#4-automatisation-ansible)
5. [Lancement](#5-lancement)
6. [Choix techniques](#6-choix-techniques)
7. [Difficultés et limites](#7-difficultés-et-limites)
8. [Arborescence du dépôt](#8-arborescence-du-dépôt)

---

## 1. Présentation, besoin et problématique

**NRclip** (renommé *Highlyo* dans l'interface, le nom NRCLIP est conservé pour ce projet) est un outil personnel de Nathan Rebourg. D'après la documentation de l'application (dépôt privé `Nathanrebourg/highlyo`), il :
- surveille des lives **Twitch**, détecte les moments « forts » (signaux du chat et de l'audio) et en tire des **clips verticaux 9:16** sous-titrés ;
- les présente dans une **application web** pensée pour le téléphone, où l'on valide, titre ou rejette chaque clip ;
- sait aussi préparer des montages à partir des rediffusions (VOD).

**Le besoin.** Faire tourner NRclip de façon fiable, sécurisée et reproductible, et pouvoir surveiller **plusieurs streamers** indépendamment.

**La problématique.** Aujourd'hui l'application est lancée sur un PC Windows avec Docker Desktop, des scripts PowerShell/`.bat` et un `docker-compose.yml` qui contient des chemins propres à ce PC (`C:/Users/…`). Cela pose plusieurs problèmes :
- l'installation est **manuelle et non reproductible** ;
- les **secrets** (clés de l'API Twitch, secret de session) sont dans un fichier `.env` local ;
- les **sauvegardes** de la base sont sur la même machine que la base ;
- il n'y a pas de **HTTPS** natif (l'application s'appuyait sur *Tailscale serve*) ;
- le dépôt d'origine note lui-même des corruptions du stockage de Docker Desktop.

**La réponse de ce projet** : décrire toute l'infrastructure « en code » avec Ansible pour que, à partir de deux VM Linux vierges (Linux + SSH), **une seule commande** installe Docker, déploie l'application, met nginx en HTTPS devant elle et planifie la sauvegarde hors machine ; **ajouter un streamer = ajouter une ligne** dans une variable.

---

## 2. Périmètre

| Catégorie | Contenu | Statut |
|---|---|---|
| **Réalisé à ce jour** | Structure du dépôt (6 rôles, 4 playbooks, inventaire, `group_vars`), `.gitignore` protégeant clés et secrets, modèle de fichier Vault (`examples/vault.example.yml`) | ✅ fait |
| | Deux VM Ubuntu 24.04 (VirtualBox, mode pont, IP fixes) créées par image cloud + cloud-init (`vm/cloud-init/`) | ✅ fait |
| | Inventaire avec les IP réelles, connexion Ansible par clé SSH vérifiée (`ansible all -m ping`) | ✅ fait |
| | Documentation : ce README, un README par rôle (en français) | ✅ fait (cette branche) |
| | Implémentation des tâches des 6 rôles (`common`, `docker`, `streamers`, `nrclip_app`, `reverse_proxy`, `backup`) | ✅ fait, validé sur les VM (`ansible-lint` + `--syntax-check` OK) |
| | Playbooks `deploy.yml`, `backup.yml`, `restore.yml`, `teardown.yml`, modèles Jinja2 (`.env`, nginx, script de sauvegarde), certificat TLS auto-signé | ✅ fait, validé sur les VM |
| | `vault.yml` réel créé et chiffré (AES256) avec les 4 secrets attendus ; présent uniquement sur les nœuds de contrôle, jamais versionné (dépôt public) | ✅ fait |
| | Tests sur les VM : déploiement complet, idempotence (2ᵉ exécution à `changed=0`), sauvegarde (`PRAGMA integrity_check` = ok), restauration, répétition de la démonstration depuis le Mac | ✅ fait (12-13 déc. 2026) |
| **Prévu, non réalisé** | Démonstration devant le jury | ⏳ semaine du 14 déc. 2026 |
| **Simplifications / évolutions abandonnées** | Pas de Docker Desktop, WSL2 pour Docker ni scripts PowerShell : remplacés par Linux + Ansible | décidé |
| | Pas de *Tailscale serve* pour le HTTPS de l'application : remplacé par nginx. (Tailscale reste utilisé pour joindre les VM depuis le Mac, voir §3.) | décidé |
| | Un conteneur worker **par streamer** (l'application d'origine a un seul worker pour toutes les chaînes) | décidé |
| | **Profil de démonstration** : fonctions non essentielles désactivées pour économiser la RAM (Demucs, Whisper sur VOD entières, rediffusions complètes, titres via Ollama, shorts des clips viewers, montages VOD automatiques) — variables `nrclip_app_*_enabled` du rôle `nrclip_app` | décidé (décision validée) |
| | Upload YouTube automatique et paiement Stripe : **hors périmètre** (désactivés par défaut dans l'application : `YOUTUBE_UPLOAD_ENABLED=false`, clés Stripe vides) | décidé (décision validée) |
| | Haute disponibilité, supervision centralisée, CI pour les rôles Ansible : non prévus | non prévu |

---

## 3. Architecture

### Machines

| Machine | Rôle | Ressources | Adresse |
|---|---|---|---|
| **Mac** | Nœud de contrôle pour la démo : exécute Ansible | — | joint les VM via Tailscale |
| **PC Windows** | Héberge VirtualBox ; *subnet router* Tailscale (annonce `192.168.1.200/32` et `192.168.1.201/32`) ; démarre les VM au démarrage du PC | — | LAN `192.168.1.0/24` |
| **WSL2 Ubuntu** (PC) | Nœud de contrôle de **secours** sur le réseau local | — | — |
| **vm-app** | Docker + application NRclip + nginx | 4 vCPU, 8 Go, 40 Go | `192.168.1.200` |
| **vm-backup** | Reçoit les copies des sauvegardes | 1 vCPU, 1 Go, 10 Go | `192.168.1.201` |

Les deux VM sont en **mode pont** (même réseau que le PC) avec une IP fixe ; Ubuntu Server 24.04 LTS, utilisateur `nathan`, clé `~/.ssh/nrclip_ed25519`, `sudo` sans mot de passe. L'accès depuis le Mac se fait par Tailscale (aucun port ouvert vers Internet). Le détail est dans [Accès distant Tailscale](#accès-distant-tailscale).

### Conteneurs (sur vm-app)

| Conteneur | Rôle | Port | Réseau |
|---|---|---|---|
| `nrclip-nginx` | reverse proxy HTTPS, **seul point d'entrée** | **80** (redirige vers 443) et **443** publiés | `infra_nrclip` |
| `nrclip-web` | application web FastAPI (interface, comptes, admin, API) | 8000, publié sur `127.0.0.1` seulement | `infra_nrclip` |
| `nrclip-worker-<name>` (un par streamer, pour la démo `nrclip-worker-anyme`) | surveille **une** chaîne Twitch : capture du live, détection, extraction des clips | aucun | `infra_nrclip` |

- **Réseau Docker** : `infra_nrclip`, `192.168.200.0/24`, interne à vm-app (`inventory/group_vars/all/vars.yml`).
- **Volumes et dossiers** (prévus) :
  - volume nommé `nrclip_data` monté sur `/data` dans le web et les workers : contient la base **SQLite** `/data/db.sqlite3` (mode WAL), les clips, etc. ;
  - dossier hôte `/opt/nrclip/backups` monté sur `/data/backups` (sauvegardes quotidiennes de l'application, volontairement hors du volume Docker) ;
  - `/opt/nrclip/vods`, `/opt/nrclip/assets`, `/opt/nrclip/videos` (VOD, médias d'intro/outro, montages) ;
  - `/opt/nrclip/nginx` (configuration et certificat) et `/opt/nrclip/streamers/<name>/` (configuration de chaque worker).
- **Code de l'application** : dépôt privé `Nathanrebourg/highlyo` (Python 3.11 ; web = FastAPI/uvicorn ; worker = Python avec `twitchAPI`, `streamlink`, `ffmpeg` ; base SQLite). Il n'y a **pas** de nginx dans l'application.

### Schéma

```mermaid
flowchart LR
  user["Navigateur / téléphone"]
  twitch(("Twitch : API + flux des lives"))

  subgraph MAC["Mac : nœud de contrôle Ansible"]
    ansible["ansible-playbook"]
  end

  subgraph PC["PC Windows : VirtualBox, réseau pont 192.168.1.0/24"]
    ts["Tailscale : subnet router"]
    subgraph APP["vm-app 192.168.1.200 : 4 vCPU, 8 Go, 40 Go"]
      subgraph NET["réseau Docker infra_nrclip 192.168.200.0/24"]
        nginx["nrclip-nginx : 80 et 443"]
        web["nrclip-web : 8000"]
        w1["nrclip-worker-anyme"]
        w2["nrclip-worker-&lt;autre&gt; (optionnel)"]
      end
      data[("volume nrclip_data : /data/db.sqlite3, WAL")]
      bk[("/opt/nrclip/backups")]
      cron["cron + rsync"]
    end
    subgraph BKP["vm-backup 192.168.1.201 : 1 vCPU, 1 Go, 10 Go"]
      store[("/srv/nrclip-backups")]
    end
  end

  ansible -->|"SSH via Tailscale"| ts
  ts -->|"SSH 22"| APP
  ts -->|"SSH 22"| BKP
  user -->|"HTTPS 443"| nginx
  nginx -->|"HTTP 8000"| web
  web --- data
  w1 --- data
  w2 --- data
  w1 -->|"HTTPS"| twitch
  w2 -->|"HTTPS"| twitch
  data -.->|"sauvegarde SQLite quotidienne par l'application"| bk
  bk --> cron
  cron -->|"rsync sur SSH"| store
```

### Flux

1. **Utilisateur → application** : navigateur → `https://192.168.1.200/` (443) → nginx → `nrclip-web:8000`. Le port 80 redirige vers 443. HTTPS est obligatoire : le cookie de session de l'application est en `https_only=True` (`web/web/main.py` du dépôt `highlyo`).
2. **Détection** : chaque worker interroge l'API Twitch (identifiants `twitch_client_id` / `twitch_client_secret`), capture le flux de **sa** chaîne et écrit clips et métadonnées dans `/data` et SQLite ; le web les lit.
3. **Sauvegarde** : l'application sauvegarde sa base chaque jour (`db_YYYYMMDD_HHMMSS.sqlite3`, API de sauvegarde en ligne de SQLite, rétention `backup_retention_days`) dans `/opt/nrclip/backups` ; le rôle `backup` les **copie par rsync sur SSH** vers vm-backup (`/srv/nrclip-backups`).
4. **Administration** : Ansible se connecte en SSH (clé ed25519) aux deux VM ; depuis le Mac, le trafic passe par Tailscale et le PC Windows.

### Dépendances et conséquences d'une indisponibilité

| Composant | Dépend de | Si la dépendance manque |
|---|---|---|
| `nrclip-nginx` | `nrclip-web` (réseau `infra_nrclip`) | nginx répond **502 Bad Gateway** ; rien n'est perdu |
| `nrclip-web` | volume `nrclip_data` (SQLite) | le site ne fonctionne pas sans base |
| `nrclip-worker-<name>` | API Twitch, Internet, volume `nrclip_data` | pas de détection pour ce streamer (l'application a un court *backoff* si `api.twitch.tv` ne se résout pas) ; les autres workers continuent |
| Copie de sauvegarde (cron) | SSH vers vm-backup | la copie échoue (visible dans le journal) ; l'application continue et garde ses sauvegardes locales |
| Déploiement Ansible | PC allumé, VM démarrées, Tailscale actif (depuis le Mac), Internet pour Docker/pip/GitHub | le déploiement ne peut pas démarrer ou échoue |
| Construction des images | Internet (Docker Hub, index PyTorch CPU, GitHub) et accès au dépôt privé | le rôle `nrclip_app` échoue |

---

## Prérequis des VM

Les deux VM tournent sous **VirtualBox** sur le PC Windows hôte, avec **Ubuntu Server 24.04 LTS** (image cloud officielle) et une carte réseau en **mode pont** (bridged) sur la carte Ethernet du PC.

| VM | Nom d'hôte | IP fixe | vCPU | RAM | Disque |
|---|---|---|---|---|---|
| VM-app | `vm-app` | 192.168.1.200/24 | 4 | 8 Go | 40 Go (VDI dynamique) |
| VM-backup | `vm-backup` | 192.168.1.201/24 | 1 | 1 Go | 10 Go (VDI dynamique) |

- Passerelle : 192.168.1.1 (box), DNS : 1.1.1.1 et 8.8.8.8. IP choisies hors de la plage DHCP de la box.
- Utilisateur `nathan`, connexion SSH **par clé uniquement** (authentification par mot de passe désactivée).
- OpenSSH Server actif ; sudo sans mot de passe via `/etc/sudoers.d/nathan` (`nathan ALL=(ALL) NOPASSWD:ALL`, droits 440), nécessaire pour `become: true`.
- Clé SSH dédiée au projet sur le nœud de contrôle : `~/.ssh/nrclip_ed25519` (ed25519, sans phrase de passe, jamais versionnée). L'inventaire la référence via `ansible_ssh_private_key_file`.
- `host_key_checking = True` : les clés d'hôte des VM doivent être dans `~/.ssh/known_hosts` (première connexion : `ssh -o StrictHostKeyChecking=accept-new nathan@192.168.1.200`).

### Création des VM

Les VM sont créées sans installateur interactif : image cloud Ubuntu 24.04 (`noble-server-cloudimg-amd64.vmdk`) convertie en VDI et agrandie, plus un ISO **cloud-init NoCloud** (volume `cidata`) qui configure au premier démarrage le nom d'hôte, l'IP fixe (netplan), l'utilisateur `nathan`, sa clé publique et le sudo. Les fichiers utilisés sont dans [`vm/cloud-init/`](vm/cloud-init/) (`user-data`, `meta-data`, `network-config`, un dossier par VM ; aucun mot de passe).

```powershell
# Exemple pour vm-backup (PowerShell, PC Windows)
$vb = 'C:\Program Files\Oracle\VirtualBox\VBoxManage.exe'
& $vb createvm --name vm-backup --ostype Ubuntu_64 --register
& $vb clonemedium disk noble.vmdk "vm-backup.vdi" --format VDI
& $vb modifymedium disk "vm-backup.vdi" --resize 10240
& $vb modifyvm vm-backup --memory 1024 --cpus 1 --nic1 bridged --bridgeadapter1 "Realtek PCIe GbE Family Controller" --uart1 0x3F8 4 --uartmode1 file serial.log
& $vb storagectl vm-backup --name SATA --add sata
& $vb storageattach vm-backup --storagectl SATA --port 0 --device 0 --type hdd --medium "vm-backup.vdi"
& $vb storagectl vm-backup --name IDE --add ide
& $vb storageattach vm-backup --storagectl IDE --port 1 --device 0 --type dvddrive --medium seed-vm-backup.iso
# ISO de seed construit avec : genisoimage -output seed-vm-backup.iso -volid cidata -joliet -rock user-data meta-data network-config
```

Démarrage / arrêt (sans interface graphique) :

```powershell
& $vb startvm vm-app --type headless ; & $vb startvm vm-backup --type headless
& $vb controlvm vm-app acpipowerbutton ; & $vb controlvm vm-backup acpipowerbutton
```

### Test de connexion

Depuis la racine du dépôt, sur le nœud de contrôle. Deux cas : **WSL2 sur le PC**, qui doit être sur le même réseau local que les VM ; **Mac**, qui joint les VM par Tailscale (voir [Accès distant Tailscale](#accès-distant-tailscale)) :

```bash
ansible all -m ping                        # pong sur vm-app et vm-backup
ansible all -m command -a hostname         # vm-app / vm-backup
ansible all -b -m command -a whoami        # root (sudo sans mot de passe)
```

---

### Accès distant Tailscale

Le Mac (nœud de contrôle de la démo) n'est pas sur le réseau local du PC qui héberge les VM. L'accès passe par **Tailscale**, un réseau privé chiffré (VPN *mesh* basé sur WireGuard) :

- Le **PC Windows** est configuré en **subnet router** : il annonce uniquement les routes `192.168.1.200/32` (vm-app) et `192.168.1.201/32` (vm-backup), par exemple `tailscale set --advertise-routes=192.168.1.200/32,192.168.1.201/32`. Ces routes doivent être **approuvées** dans la console d'administration Tailscale.
- Le **Mac** est connecté au même *tailnet* et **accepte les routes** annoncées (`tailscale set --accept-routes`, activé par défaut sur macOS). Il joint alors les VM directement par leur IP `192.168.1.200` / `192.168.1.201`, sans modification de l'inventaire.
- Aucun port n'est ouvert sur la box vers Internet : Tailscale établit la connexion sortante.
- **Démarrage automatique des VM** : une **tâche planifiée** Windows démarre les deux VM au démarrage du PC (`VBoxManage startvm vm-app --type headless`, idem `vm-backup`).
- **Secours** : lancer Ansible depuis **WSL2** sur le PC, directement sur le réseau local.

Vérification rapide depuis le Mac : `ping 192.168.1.200`, puis `ansible all -m ping`.

#### Procédure réalisée (8 décembre 2026)

Tailnet : `nathanreb69@gmail.com` ; appareils concernés : **`nathan`** (PC Windows, 100.111.199.54) et **`macbook-air-de-nathan-2`** (Mac, 100.97.67.62).

**1. Annoncer les routes depuis le PC (PowerShell)**

```powershell
tailscale status                                                         # Tailscale connecté, PC « nathan » en ligne
tailscale set --advertise-routes=192.168.1.200/32,192.168.1.201/32
tailscale debug prefs | Select-String -Context 0,3 AdvertiseRoutes        # vérifie les 2 routes annoncées
```

Seules les deux IP des VM sont annoncées (pas tout le `192.168.1.0/24`), ce qui évite un conflit avec le réseau local du Mac, lui aussi en `192.168.1.0/24` mais derrière une autre box.

**2. Approuver les routes dans la console d'administration**

1. Ouvrir <https://login.tailscale.com/admin/machines>.
2. Sur la ligne de la machine **`nathan`** (le **PC Windows**) : **« … »** → **Edit route settings…**
3. Cocher **192.168.1.200/32** et **192.168.1.201/32**, puis **Save**.

> ⚠️ Piège rencontré : il faut choisir le **PC `nathan`**, pas le Mac (`macbook-air-de-nathan-2`). C'est le PC qui annonce les routes.

Vérification (sur le Mac) : `tailscale status --json` doit montrer, pour le pair `Nathan`, `PrimaryRoutes` = `192.168.1.200/32` et `192.168.1.201/32`.

**3. Accepter les routes sur le Mac**

```bash
tailscale up --accept-routes          # démarre Tailscale et accepte les routes annoncées
route -n get 192.168.1.200            # interface : utun…  (et non en0)
route -n get 192.168.1.201            # interface : utun…
```

**4. Transfert IP Windows**

Non nécessaire : le transfert IP des interfaces Windows (`Ethernet`, `Tailscale`) est resté désactivé et SSH/Ansible fonctionnent via Tailscale (Tailscale route lui-même le trafic du sous-réseau).

**5. Test de connexion depuis le Mac**

```bash
ssh -i ~/.ssh/nrclip_ed25519 -o StrictHostKeyChecking=accept-new nathan@192.168.1.200 hostname   # vm-app
ssh -i ~/.ssh/nrclip_ed25519 -o StrictHostKeyChecking=accept-new nathan@192.168.1.201 hostname   # vm-backup
cd ~/SAE5.02 && ansible all -m ping                                                              # pong ×2
```

Le **ping ICMP** depuis le Mac vers les VM ne répond pas à travers Tailscale, alors que **TCP (SSH 22)** passe : se fier au port 22 ou à `ansible all -m ping`, pas à `ping`.

```mermaid
flowchart LR
  mac["Mac : Ansible"] -->|"Tailscale (chiffré)"| pc["PC Windows : subnet router Tailscale"]
  pc -->|"192.168.1.200/32"| a["vm-app"]
  pc -->|"192.168.1.201/32"| b["vm-backup"]
  wsl["WSL2 sur le PC (secours)"] -->|"LAN"| a
  wsl -->|"LAN"| b
```

*Cette configuration (routes, tâche planifiée) n'est pas versionnée dans ce dépôt ; elle est réalisée sur le PC et le Mac.*

#### Démarrage automatique des VM au démarrage du PC

La connexion automatique de Windows est activée pour l'utilisateur `natha` : une tâche planifiée **« NRclip Start VMs »** se déclenche **à l'ouverture de session, avec un délai de 30 s**. Elle exécute `C:\Users\natha\nrclip-vms\start-vms.ps1`, qui :

1. attend que la box (`192.168.1.1`) réponde (maximum 3 min) ;
2. démarre **vm-app** puis **vm-backup** en **headless** (`VBoxManage startvm <vm> --type headless`) si elles ne tournent pas déjà ;
3. **garde-fou** : si une VM ne répond pas au ping après 4 min, la redémarre une fois (`VBoxManage controlvm <vm> reset`) ;
4. écrit le résultat dans `C:\Users\natha\nrclip-vms\start-vms.log`.

Testée le 8 décembre 2026 : VM éteintes, tâche lancée, les deux VM répondent au bout d'environ 20 s.

#### Checklist avant la démo

1. Allumer le PC Windows à distance avec la prise connectée.
2. Attendre environ **3 minutes** (démarrage de Windows, connexion automatique, démarrage des VM par la tâche « NRclip Start VMs »).
3. Sur le Mac, vérifier que Tailscale est connecté : `tailscale status` (le PC `nathan` doit apparaître en ligne).
4. `route -n get 192.168.1.200` : l'interface doit être `utun…`.
5. `cd ~/SAE5.02 && ansible all -m ping` : deux **pong**.
6. En cas de problème : secours depuis **WSL2** sur le PC (réseau local), ou consulter `start-vms.log` sur le PC.

---

## 4. Automatisation Ansible

### Rôles

| Rôle | Responsabilité | Variables principales | Dépend de | Hôtes | Statut |
|---|---|---|---|---|---|
| [`common`](roles/common/README.md) | socle des VM : paquets, fuseau, SSH durci, pare-feu UFW | `common_packages`, `common_ufw_extra_tcp_ports` | — | `all` | implémenté (à valider) |
| [`docker`](roles/docker/README.md) | Docker Engine + Compose (dépôt officiel), SDK Python | `docker_packages`, `docker_users` | `common` | `app` | implémenté (à valider) |
| [`streamers`](roles/streamers/README.md) | valide `streamers`, prépare la configuration d'un worker par streamer | `streamers`, `streamers_name_regex` | `docker` | `app` | implémenté (à valider) |
| [`nrclip_app`](roles/nrclip_app/README.md) | code, `.env`, réseau, volumes, conteneurs `nrclip-web` et `nrclip-worker-<name>` | `nrclip_app_repo_version`, `nrclip_app_*_memory`, fonctions activées | `docker`, `streamers` | `app` | implémenté (à valider) |
| [`reverse_proxy`](roles/reverse_proxy/README.md) | nginx `nrclip-nginx` : HTTPS → `nrclip-web:8000` | `reverse_proxy_server_name`, `reverse_proxy_tls_mode` | `nrclip_app` | `app` | implémenté (à valider) |
| [`backup`](roles/backup/README.md) | copie rsync des sauvegardes vers vm-backup, rétention, restauration | `backup_retention_days`, `backup_cron_hour`, `backup_remote_dir` | `common`, `nrclip_app` | `all` (selon le groupe) | implémenté (à valider) |

**Pourquoi des rôles séparés ?** Chaque rôle a une seule responsabilité et un cycle de vie propre : `common` et `backup` concernent les deux machines, `docker` est une plateforme qui change rarement, `nrclip_app` change à chaque version de l'application, `streamers` est piloté par les données, `reverse_proxy` porte la sécurité réseau. On peut ainsi les relancer, les tester et les expliquer séparément.

### Playbooks

| Playbook | Rôle |
|---|---|
| `playbooks/deploy.yml` | déploiement complet (3 plays, voir ordre ci-dessous) |
| `playbooks/backup.yml` | déclenche une copie de sauvegarde immédiate |
| `playbooks/restore.yml` | restaure une sauvegarde choisie avec `-e restore_backup_file=<fichier>` |
| `playbooks/teardown.yml` | supprime les ressources applicatives ; **les données sont conservées sauf `-e delete_data=true`** |

### Ordre de déploiement (`playbooks/deploy.yml`)

1. `common` sur **toutes** les VM ;
2. sur `vm-app` : `docker` → `streamers` → `nrclip_app` → `reverse_proxy` ;
3. `backup` sur **toutes** les VM (tâches filtrées selon le groupe : réception sur vm-backup, planification de la copie sur vm-app).

`streamers` passe avant `nrclip_app` car il prépare les fichiers de configuration que `nrclip_app` monte dans les conteneurs ; `reverse_proxy` passe après car il a besoin du réseau et de `nrclip-web` ; `backup` est en dernier car il a besoin du dossier de sauvegarde de l'application.

### Inventaire et variables

- `inventory/hosts.yml` : groupes `app` (`vm-app`, 192.168.1.200) et `backup` (`vm-backup`, 192.168.1.201), `ansible_user: nathan`, clé `~/.ssh/nrclip_ed25519`.
- `inventory/group_vars/all/vars.yml` : variables communes non secrètes.
- `inventory/group_vars/app.yml` : variables du groupe `app` (ports UFW 80 et 443).
- `roles/<rôle>/defaults/main.yml` : valeurs par défaut de chaque rôle.

**Variables à modifier pour changer le comportement sans toucher aux tâches** :

| Variable | Où | Effet |
|---|---|---|
| `streamers` | `inventory/group_vars/all/vars.yml` | un worker par entrée : ajouter/retirer un streamer ajoute/supprime son conteneur `nrclip-worker-<name>` |
| `backup_retention_days` (14) | idem | rétention des sauvegardes (application et vm-backup) |
| `docker_network_name`, `docker_network_subnet` | idem | réseau Docker |
| `delete_data` (`false`) | idem, ou `-e delete_data=true` | effacement des données par `teardown.yml` |
| `nrclip_app_repo_version` | `roles/nrclip_app/defaults/main.yml` | version de l'application déployée |
| `nrclip_app_*_memory`, `nrclip_app_*_cpus` | idem | limites de ressources des conteneurs |
| `nrclip_app_music_removal_enabled`, `nrclip_app_semantic_vod_selection_enabled`, `nrclip_app_replay_enabled`, `nrclip_app_titles_v2_enabled`, `nrclip_app_early_shorts_enabled`, `nrclip_app_auto_vod_channels` | idem | profil de démonstration : toutes à `false` (ou vide) pour économiser la RAM (décision validée) |
| `reverse_proxy_tls_mode`, `reverse_proxy_server_name` | `roles/reverse_proxy/defaults/main.yml` | certificat auto-signé ou fourni, nom du serveur |
| `backup_cron_hour`, `backup_cron_minute` | `roles/backup/defaults/main.yml` | heure de la copie |

### Ansible Vault

Le Vault protège les **trois secrets** de l'application, plus la clé de déploiement (voir plus bas) :

| Secret | Pourquoi le protéger |
|---|---|
| `twitch_client_id`, `twitch_client_secret` | identifiants de l'application Twitch de Nathan : qui les possède peut appeler l'API Twitch en son nom |
| `session_secret` | clé de signature des cookies de session : qui la possède peut forger une session valide, y compris administrateur |

Le dépôt est **public** : sans chiffrement, ces valeurs seraient lisibles par tous. Elles sont dans `inventory/group_vars/all/vault.yml`, chiffré en AES256 et chargé automatiquement par Ansible. **Ce fichier est créé** sur les nœuds de contrôle (Mac, WSL) mais **n'est pas dans le dépôt** : même chiffré, il est exclu par `.gitignore` parce que le dépôt est public. Après un clone, il faut donc le recréer à partir du modèle factice `examples/vault.example.yml`, sinon la première tâche du rôle `nrclip_app` (« Vérifier que les secrets du Vault sont présents ») arrête volontairement le déploiement avec un message clair. Cette tâche vérifie que `twitch_client_id`, `twitch_client_secret`, `session_secret` et `nrclip_deploy_key` sont définis et non vides :

```bash
cp examples/vault.example.yml inventory/group_vars/all/vault.yml
# remplacer les valeurs factices, puis chiffrer :
ansible-vault encrypt inventory/group_vars/all/vault.yml
ansible-vault edit inventory/group_vars/all/vault.yml    # modifier
ansible-vault view inventory/group_vars/all/vault.yml    # lire
```

Le **mot de passe du Vault n'est jamais versionné** (`.gitignore` exclut `.vault_pass*`) : on le saisit avec `--ask-vault-pass` ou on le met dans un fichier local référencé par `vault_password_file` dans `ansible.cfg` (ligne commentée). Le modèle factice est volontairement **hors** de `group_vars/` pour qu'Ansible ne le charge jamais comme de vraies variables. Les tâches qui manipulent ces valeurs utilisent `no_log: true`. Le Vault contient aussi **`nrclip_deploy_key`**, la clé de déploiement SSH **en lecture seule** qui permet à vm-app de cloner le dépôt privé de l'application `Nathanrebourg/highlyo` (décision validée).

### Idempotence

Principe : utiliser des **modules déclaratifs** (`apt`, `template`, `file`, `ufw`, `community.docker.*`, `cron`, `authorized_key`…) plutôt que `command`/`shell`, et, si une commande est inévitable, `creates:` / `changed_when:`. Les redémarrages passent par des *handlers* (déclenchés seulement si un fichier change). Vérification prévue : lancer `deploy.yml` **deux fois** ; la 2ᵉ exécution doit afficher `changed=0` pour toutes les machines (`--check --diff` permet de prévisualiser). *Cette vérification reste à faire sur les VM (les rôles sont écrits mais n'ont pas encore été exécutés).*

---

### Implémentation

Les rôles suivent les décisions ci-dessus ; les points non évidents sont décrits dans le README de chaque rôle. En résumé :
- conteneurs gérés par les modules `community.docker` (pas de `docker compose`), images `nrclip-web` / `nrclip-worker` taguées avec le commit Git déployé (reconstruites seulement quand le code change) ;
- un worker `nrclip-worker-<name>` par streamer, avec son `monitored_channels.json` et `CHANNEL_NAMES` ; seul le premier worker garde la sauvegarde périodique de l'application ;
- nginx monte son dossier de configuration en entier et teste la configuration (`nginx -t`) avant de la recharger ;
- sauvegarde : clé SSH générée sur vm-app et autorisée sur vm-backup par `delegate_to`, clé d'hôte de vm-backup tirée des faits Ansible ;
- `deploy.yml` porte un tag par rôle (`--tags docker`, `--tags nrclip_app`…).

## 5. Lancement

> Les commandes de déploiement ci-dessous sont implémentées mais **pas encore validées sur les VM** (seuls le test de connexion, `ansible-lint` et `--syntax-check` ont été exécutés).

**Prérequis sur le nœud de contrôle (Mac)** : Ansible ≥ 2.15, Tailscale connecté (route vers `192.168.1.200` et `192.168.1.201` annoncée par le PC), clé `~/.ssh/nrclip_ed25519`, clés d'hôte des VM dans `known_hosts`. Le PC Windows doit être allumé (les VM démarrent avec lui). **Secours** : lancer les mêmes commandes depuis WSL2 sur le PC, sur le réseau local. Streamer de la démo : **Anyme**, login Twitch `anyme023` (vérifié : [twitch.tv/anyme023](https://www.twitch.tv/anyme023)), défini dans `streamers`.

```bash
git clone https://github.com/Nathanrebourg/SAE5.02.git && cd SAE5.02
ansible-galaxy collection install -r requirements.yml     # collections community.docker, etc.

# 1. Connexion
ansible all -m ping

# 2. Secrets (une seule fois après un clone : vault.yml n'est pas versionné)
cp examples/vault.example.yml inventory/group_vars/all/vault.yml
$EDITOR inventory/group_vars/all/vault.yml      # vraies valeurs
ansible-vault encrypt inventory/group_vars/all/vault.yml

# 3. Déploiement complet
ansible-playbook playbooks/deploy.yml --ask-vault-pass
ansible-playbook playbooks/deploy.yml --ask-vault-pass            # 2ᵉ passage : changed=0 attendu

# Prévisualisation sans modifier les VM
ansible-playbook playbooks/deploy.yml --ask-vault-pass --check --diff

# Une seule machine / un seul groupe
ansible-playbook playbooks/deploy.yml --ask-vault-pass --limit app

# 4. Sauvegarde, restauration, suppression
ansible-playbook playbooks/backup.yml   --ask-vault-pass
ansible-playbook playbooks/restore.yml  --ask-vault-pass -e restore_backup_file=db_YYYYMMDD_HHMMSS.sqlite3
ansible-playbook playbooks/teardown.yml --ask-vault-pass                      # conserve les données
ansible-playbook playbooks/teardown.yml --ask-vault-pass -e delete_data=true  # efface aussi les données
```

**Ajouter un streamer** : ajouter `- name: <nom>` / `channel: <chaîne Twitch>` dans `streamers` (`inventory/group_vars/all/vars.yml`), puis relancer `deploy.yml` : un conteneur `nrclip-worker-<nom>` apparaît.

**Contrôles prévus après déploiement** : `docker ps` sur vm-app (1 web, 1 nginx, N workers) ; `curl -k https://192.168.1.200/` ; présence d'un fichier `db_*.sqlite3` dans `/srv/nrclip-backups` sur vm-backup ; `ansible-lint` et `ansible-playbook --syntax-check` sur le dépôt.

---

## 6. Choix techniques

| Choix | Justification |
|---|---|
| **Ansible** | sans agent (SSH seul), déclaratif, idempotent, lisible : adapté à deux VM ; remplace les scripts PowerShell manuels de l'application |
| **Deux VM séparées** (app / backup) | la sauvegarde est sur une machine distincte de celle de la base ; vm-backup est minimale (1 Go) car elle ne fait que stocker |
| **Ubuntu Server 24.04 LTS** | version à support long, paquets Docker officiels disponibles |
| **VM créées depuis l'image cloud Ubuntu + cloud-init (NoCloud)** | pas d'installateur interactif : IP fixe, utilisateur `nathan`, clés SSH, `sudo` sans mot de passe et SSH par clé uniquement sont décrits dans des fichiers versionnés (`vm/cloud-init/`) ; la création est reproductible |
| **VirtualBox en mode pont, IP fixes** | les VM sont de vraies machines du réseau local, joignables par Ansible ; les IP fixes (hors plage DHCP) rendent l'inventaire stable |
| **Docker / conteneurs** | l'application fournit déjà des Dockerfile ; isolation, limites de ressources, déploiement reproductible |
| **Un worker par streamer** | isolation (un streamer en difficulté n'arrête pas les autres), limites de ressources par conteneur, ajout/retrait par simple variable. Contrepartie : plus de mémoire (voir limites) |
| **nginx en reverse proxy HTTPS** | l'application exige HTTPS (cookie de session `https_only`) et n'a pas de proxy ; nginx centralise TLS et n'expose que 80/443 ; `nrclip-web` n'écoute que sur `127.0.0.1` |
| **Certificat auto-signé (prévu)** | pas de nom de domaine public ; suffisant pour un réseau privé ; `server_name` = IP de vm-app (décision validée) |
| **SQLite conservée** | choix de l'application, non modifié ; sauvegardes via l'API de sauvegarde en ligne de SQLite (copie cohérente, contrairement à une copie du fichier ouvert) |
| **Sauvegarde : application + rsync/SSH** | on réutilise la sauvegarde quotidienne de l'application (rétention incluse) et on ajoute seulement le transfert hors machine ; rsync ne recopie que le nouveau |
| **Ansible Vault** | secrets chiffrés (AES256), `vault.yml` gardé hors du dépôt public ; modèle factice fourni dans `examples/` |
| **Pare-feu UFW + SSH par clé** | surface minimale : 22, 80, 443 sur vm-app, 22 sur vm-backup (limite : voir plus bas pour Docker) |
| **Nœud de contrôle : Mac via Tailscale** | le Mac est sur un autre réseau que les VM ; le PC Windows annonce les deux IP des VM (*subnet router*) : aucun port n'est ouvert vers Internet. WSL2 sur le PC reste le plan de secours sur le réseau local |
| **Profil de démonstration** (fonctions lourdes désactivées) | l'application d'origine est dimensionnée pour un PC de 32 Go (limites 18 Go + 6 Go) ; vm-app n'a que 8 Go : on garde la détection des lives et la préparation des clips, et on coupe le reste |
| **Collections `community.docker`, `ansible.posix`…** (`requirements.yml`) | modules maintenus pour Docker, UFW, certificats, rsync plutôt que des commandes shell |

---

## 7. Difficultés et limites

### Difficultés rencontrées et solutions
- **Infrastructure sur le PC Windows de la maison, pilotée à distance** : le laboratoire (PC, VirtualBox, VM) est chez Nathan et il y accède à distance (allumage du PC par prise connectée, Tailscale). C'est plus délicat qu'un travail en local : il faut que le PC soit allumé et connecté, et chaque changement se fait à distance. → automatisation Ansible pour limiter les manipulations manuelles, démarrage automatique des VM, nœud de secours WSL2 sur le PC.
- **Le Mac (nœud de contrôle) n'est pas sur le même réseau que les VM** → Tailscale avec le PC Windows en *subnet router* (voir [Accès distant Tailscale](#accès-distant-tailscale)) ; WSL2 conservé en secours.
- **VirtualBox avec Hyper-V actif sur le PC Windows** : lors de la mise en place, **vm-app s'est bloquée au premier démarrage** (Docker Desktop utilise Hyper-V). → VM débloquée avec `VBoxManage controlvm vm-app reset`.
- **Application dimensionnée pour 18 Go de RAM alors que vm-app n'en a que 8** → profil de démonstration (fonctions lourdes désactivées) et limites de ressources par conteneur (web 2 Go, worker 1,5 Go).
- **Application conçue pour un PC Windows** (chemins `C:/Users/…`, scripts PowerShell) → l'infrastructure remplace les chemins par des dossiers Linux.
- **Le Vault d'exemple était chargé comme de vraies variables** (il était dans `group_vars/all/`) → déplacé dans `examples/` : un secret factice ne peut plus être utilisé par erreur.
- **Squelettes `ansible-galaxy` bruts** (métadonnées par défaut, documentation anglaise) → rôles documentés et `meta/main.yml` nettoyés.

### Limites identifiées
- **Rôles non validés sur les VM** : les tâches sont écrites et passent `ansible-lint` / `--syntax-check`, mais le premier déploiement réel et la vérification `changed=0` au 2ᵉ passage restent à faire.
- **Mémoire** : l'application d'origine réserve jusqu'à 18 Go (worker) + 6 Go (web) ; vm-app n'a que 8 Go. D'où le profil de démonstration (fonctions lourdes désactivées) et des limites réduites par conteneur, validées : web 2 Go / 1,5 CPU, worker 1,5 Go / 1 CPU. Chaque worker supplémentaire consomme de la mémoire.
- **Un worker par streamer vs l'application** : l'application surveille normalement toutes les chaînes dans un seul worker et lit sa liste dans `/data/monitored_channels.json`. Avec plusieurs workers sur le même volume, il faut un fichier propre à chaque worker (monté par Ansible) ; l'édition de la liste depuis `/admin` ne sera plus répercutée sur les workers. Certaines tâches globales de l'application (sauvegarde quotidienne, surveillance des VOD) tournent dans **chaque** worker. **Décision** : la liste des streamers est gérée uniquement par la variable Ansible `streamers` (plus par `/admin`). Le comportement réel (fichier par worker, tâches globales dupliquées) reste à **vérifier lors de l'implémentation**.
- **SQLite partagée** entre le web et plusieurs workers : un seul écrivain à la fois (mode WAL, délai d'attente de 5 s configuré par l'application) ; risque de verrouillage en charge.
- **Sauvegarde sur le même PC physique** : vm-backup est une VM du même PC et du même disque ; cela protège d'une erreur logicielle, pas de la panne ou du vol du PC. Une copie externe serait nécessaire.
- **Docker contourne UFW** pour les ports publiés : seul nginx (80/443) est publié sur le réseau ; `nrclip-web` est lié à `127.0.0.1`.
- **Certificat auto-signé** : avertissement du navigateur à accepter une fois.
- **Dépendance au PC domestique et à Tailscale** : si le PC est éteint, ou si Tailscale est coupé (côté PC ou côté Mac), les VM sont injoignables depuis le Mac et la démonstration est impossible (repli : WSL2 sur le PC, réseau local). Le démarrage automatique des VM au démarrage du PC réduit le risque, sans l'éliminer.
- **Première construction des images longue** et dépendante d'Internet (PyTorch CPU, Docker Hub, GitHub) ; **dépôt applicatif privé** : la clé de déploiement en lecture seule stockée dans le Vault est nécessaire.
- **Pas de tests automatisés** ni de supervision pour l'instant (seulement `ansible-lint` et `--syntax-check`) ; l'état d'`ansible-lint` est suivi à chaque modification.
- **Titres générés par Ollama** : le service n'existe pas sur la VM ; la fonction est donc désactivée (profil de démonstration).

---

## 8. Arborescence du dépôt

```
README.md                      # ce document
LICENSE                        # MIT
ansible.cfg                    # inventaire, roles_path, host_key_checking, become
requirements.yml               # collections Ansible
examples/
  vault.example.yml            # modèle FACTICE des secrets (non chargé par Ansible)
inventory/
  hosts.yml                    # vm-app, vm-backup
  group_vars/
    app.yml                    # variables du groupe app (ports UFW)
    all/
      vars.yml                 # streamers, réseau Docker, rétention, delete_data
      vault.yml                # secrets réels CHIFFRÉS (créé en local, ignoré par git)
playbooks/                     # deploy, backup, restore, teardown
roles/                         # common, docker, streamers, nrclip_app, reverse_proxy, backup
  <rôle>/{defaults,vars,tasks,handlers,meta,tests}/  +  README.md
vm/cloud-init/                 # user-data, meta-data, network-config de chaque VM
```
