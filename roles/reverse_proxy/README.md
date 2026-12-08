# Rôle `reverse_proxy`

> **État : NON IMPLÉMENTÉ** (squelette `ansible-galaxy`). Ce document décrit le comportement **prévu** ; `tasks/main.yml` est encore vide. Les valeurs par défaut de `defaults/main.yml` sont des propositions pas encore consommées par des tâches.

## Responsabilité
Fournir le point d'entrée **HTTPS** de l'application avec un conteneur nginx `nrclip-nginx`. Ce composant est **ajouté par l'infrastructure** : l'application elle-même n'embarque pas de reverse proxy et utilisait *Tailscale serve* pour le HTTPS.

Il est indispensable : le cookie de session de l'application est déclaré `https_only=True` (`web/web/main.py` du dépôt `highlyo`, ligne 68), donc la connexion ne fonctionne qu'en HTTPS (ou sur `localhost`).

Comportement prévu :
- générer un certificat TLS auto-signé (`reverse_proxy_tls_mode: selfsigned`, modules `community.crypto`) ou utiliser un certificat fourni (`provided`) ;
- générer `nginx.conf` depuis un modèle Jinja2 : port 80 → redirection 301 vers HTTPS ; port 443 → `proxy_pass http://nrclip-web:8000` avec les en-têtes `Host`, `X-Forwarded-For` et `X-Forwarded-Proto` ;
- démarrer `nrclip-nginx` sur le réseau `infra_nrclip` (résolution du nom `nrclip-web` par le DNS de Docker), ports 80 et 443 publiés ;
- tester la configuration (`nginx -t`) avant rechargement (handler).

## Variables
| Variable | Défaut | Rôle |
|---|---|---|
| `reverse_proxy_container` | `nrclip-nginx` | nom du conteneur |
| `reverse_proxy_image` | `nginx:stable-alpine` | image |
| `reverse_proxy_conf_dir` | `/opt/nrclip/nginx` | configuration et certificats sur vm-app |
| `reverse_proxy_http_port` / `_https_port` | `80` / `443` | ports publiés |
| `reverse_proxy_server_name` | `{{ ansible_host }}` | nom/IP du certificat et du `server_name` |
| `reverse_proxy_tls_mode` | `selfsigned` | `selfsigned` ou `provided` |
| `reverse_proxy_upstream` | `nrclip-web:8000` | cible du proxy |
| `reverse_proxy_client_max_body_size` | `100m` | taille maximale des envois |
| `reverse_proxy_read_timeout` | `300s` | délai de lecture du proxy |

**Décision validée** : certificat **auto-signé** (pas de nom de domaine public ; le navigateur affichera un avertissement à accepter une fois) et `reverse_proxy_server_name` = adresse IP de vm-app (`ansible_host` = 192.168.1.200).

## Dépendances
`nrclip_app` (réseau `infra_nrclip` et conteneur `nrclip-web`). Si `nrclip-web` est arrêté, nginx reste actif mais renvoie **502 Bad Gateway**.

## Exemple
```yaml
- name: Reverse proxy HTTPS
  hosts: app
  roles:
    - reverse_proxy
```

## Idempotence et tests prévus
`community.crypto` ne régénère pas un certificat valide ; `template` + handler `reload nginx` ; conteneur recréé seulement si sa définition change. Tests : `uri` sur `https://<IP-vm-app>/` (`validate_certs: false` pour un certificat auto-signé) et vérification que `http://` redirige vers `https://`.
