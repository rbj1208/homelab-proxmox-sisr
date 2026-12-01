# Homelab Proxmox VE

Infrastructure virtualisée hébergée sur un ancien PC portable fanless, montée pour pratiquer l'administration système, le réseau et la sécurité en parallèle de mon BTS SIO (option SISR).

## Architecture réseau

Les services sont isolés dans des conteneurs Linux (LXC) sur le réseau local `192.168.1.0/24`. Aucun port n'est ouvert sur la box internet.

```text
                        [ Box FAI / Passerelle ]
                             192.168.1.254
                                   |
                    +--------------+--------------+
                    v                             v
        [ Poste Administrateur ]      [ Hôte Proxmox VE ]
          ThinkPad (Windows 11)        PC Portable Fanless
           DNS : 192.168.1.122            192.168.1.121
           (Secours : 1.1.1.1)                  |
                    |                    (Bridge vmbr0)
                    |         +-----------------+-----------------+
                    |         v                 v                 v
                    |   [ CT 100 : DNS ]  [ CT 101 : Vault ]  [ CT 102 : Dashboard ]
                    |   192.168.1.122      192.168.1.123       192.168.1.124
                    |   Pi-hole (LXC)     Vaultwarden         Homarr (:7575)
                    |                            |
                    +---- Tunnel Tailscale (HTTPS) ---+
```

## Plan d'adressage IP

| ID | Hôte | Environnement | IP | Ports | Rôle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Node | `proxmox` | Proxmox VE | `192.168.1.121/24` | `8006` (HTTPS), `22` (SSH) | Hyperviseur, pont réseau `vmbr0`, sauvegardes ZSTD |
| CT 100 | `pihole` | Debian 12 (LXC) | `192.168.1.122/24` | `53` (DNS), `80` (HTTP) | Résolution DNS locale et filtrage |
| CT 101 | `vaultwarden` | Debian 12 + Docker | `192.168.1.123/24` | `80` (HTTP), `443` (Tailscale) | Gestionnaire de mots de passe (compatible Bitwarden) |
| CT 102 | `dashboard` | Debian 12 + Docker | `192.168.1.124/24` | `7575` (HTTP) | Portail Homarr et suivi des ressources |

## Points techniques mis en place

* **Conteneurs LXC :** choix des conteneurs plutôt que de VM complètes pour limiter la charge sur une machine sans ventilateur (moins de 2 % de CPU et environ 25 % de RAM utilisés en continu).
* **Accès distant sans ouverture de port :** exposition de Vaultwarden en HTTPS uniquement sur mon réseau privé Tailscale (`tailscale serve`), après activation de `/dev/net/tun` sur le conteneur LXC.
* **Restriction des accès :** désactivation de la création de nouveaux comptes sur Vaultwarden (`SIGNUPS_ALLOWED=false`) une fois mes identifiants importés.
* **Monitoring via API :** liaison entre Homarr et l'API Proxmox avec un token dédié (`root@pam!homarr`) et ajout du certificat racine Proxmox (`pve-root-ca.pem`) dans Homarr pour valider le HTTPS local.
* **Sauvegardes :** snapshots réguliers des trois conteneurs au format ZSTD depuis Proxmox.

## Aperçu

![Dashboard Homarr](docs/homarr.png)

![Proxmox LXC](docs/proxmox.png)
