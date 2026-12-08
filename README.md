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

Adresses IP : voir [Prérequis des VM](#prérequis-des-vm) et `inventory/hosts.yml`.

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

Depuis la racine du dépôt, sur le nœud de contrôle (qui doit être sur le même réseau local que les VM) :

```bash
ansible all -m ping                        # pong sur vm-app et vm-backup
ansible all -m command -a hostname         # vm-app / vm-backup
ansible all -b -m command -a whoami        # root (sudo sans mot de passe)
```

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
