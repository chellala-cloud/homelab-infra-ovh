# 🛡️ Infrastructure Réseau & Sécurité Multi-VLAN sur Proxmox VE

![Proxmox](https://img.shields.io/badge/Proxmox_VE-9.x-E57000?logo=proxmox&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-2.9.x-212F3D?logo=pfsense&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-v3-24A1DE?logo=traefik&logoColor=white)
![Licence](https://img.shields.io/badge/License-MIT-blue.svg)

> **Projet de déploiement d'une infrastructure d'entreprise sécurisée sur serveur dédié OVHcloud.**  
> Ce dépôt documente l'architecture réseau complète : segmentation par VLANs sous pfSense, filtrage applicatif (Traefik, WAF, CrowdSec), durcissement système et observabilité.

---

## Vue d'ensemble de l'architecture

Architecture cible :

```mermaid
graph TD
    Internet[Internet / IP additionnelle OVH] -->|vMAC OVH| VMBR0[vmbr0 - Bridge WAN L2]

    subgraph Proxmox [Hôte Proxmox VE]
        VMBR0 -->|WAN| PFSENSE[VM pfSense]
        PFSENSE -->|LAN / 192.168.100.1| VMBR101[vmbr101 - Bridge LAN]

        subgraph Network_Segmentation [Réseau Interne & VLANs segmentés]
            VMBR101 --> VLAN10[VLAN 10 - DMZ]
            VMBR101 --> VLAN20[VLAN 20 - APP]
            VMBR101 --> VLAN30[VLAN 30 - DATA]
            VMBR101 --> VLAN40[VLAN 40 - MGMT]
            VMBR101 --> VLAN50[VLAN 50 - SERVICES]

            VLAN10 --> DMZ_Stack[Traefik / CrowdSec / WAF]
            VLAN20 --> APP_Stack[Serveur web / Apache / PHP]
            VLAN30 --> DATA_Stack[Base de données]
            VLAN40 --> MGMT_Stack[Monitoring / Backup / PBS]
            VLAN50 --> SERVICES_Stack[Cache de paquets apt-cacher-ng]
        end
    end

    classDef host fill:#2b2b2b,stroke:#4caf50,stroke-width:2px,color:#fff;
    classDef router fill:#003366,stroke:#0066cc,stroke-width:2px,color:#fff;
    class Proxmox host;
    class PFSENSE router;
```

---

## Où j'en suis

| Étape | Statut |
| :--- | :--- |
| Serveur Proxmox installé et accès sécurisé (pare-feu OVH, SSH par clé, double authentification) | Fait |
| pfSense installé et accessible par tunnel SSH, sur un réseau d'installation temporaire | Fait |
| Bascule du WAN de pfSense sur l'IP additionnelle (anciennement « IP failover » chez OVH), avec sa vMAC et son pare-feu OVH | Fait |
| VPN WireGuard (un seul client autorisé : mon PC) | Fait |
| Pare-feu de l'hôte (nftables), SSH durci, Fail2ban, test de redémarrage | Fait |
| Pont VLAN-aware, quatre VLAN créés et assignés dans pfSense, règles de base (DNS, heure, mises à jour) | Fait |
| DNS de pfSense (transmission, DNSSEC) et heure vérifiés | Fait |
| Première VM dans le VLAN APP (20) : DNS, heure et mises à jour testés | Fait |
| VLAN 50 SERVICES et cache de paquets (apt-cacher-ng) : les VM se mettent à jour sans sortie vers Internet | Fait |
| Pare-feu OVH de l'IP additionnelle : règles DNS et NTP restreintes à des serveurs précis | Fait |
| SSH de pfSense vérifié désactivé | Fait |
| Reverse proxy, WAF, CrowdSec | À faire |
| Application hébergée | À choisir |
| Sauvegarde et supervision | À faire |

pfSense a besoin d'Internet pour s'installer, alors que l'IP additionnelle d'OVH n'a pas d'accès direct à la passerelle. Je l'ai donc installé d'abord derrière un **sas NAT temporaire** sur l'hôte, puis j'ai basculé son WAN sur l'IP additionnelle. Le sas a été retiré une fois le VPN validé. Le raisonnement et les incidents sont dans [docs/03-pfsense.md](docs/03-pfsense.md).

---

## Infrastructure physique

| Composant | Spécification |
| :--- | :--- |
| **Fournisseur** | OVHcloud, serveur dédié |
| **CPU** | Intel Xeon E3-1230v6 — 4c/8t — 3.5/3.9 GHz |
| **RAM** | 32 Go ECC 2133 MHz |
| **Stockage** | 2×2 To HDD SATA, RAID logiciel |
| **Hyperviseur** | Proxmox VE 9 (template officiel OVHcloud) |

---

## Segmentation réseau

Deux adresses publiques mènent au serveur, par deux portes distinctes : l'IP principale mène à l'hôte Proxmox (filtrée par le pare-feu OVH et par nftables), l'IP additionnelle mène à pfSense, qui porte le VPN et protège les machines virtuelles. pfSense n'est donc pas devant l'hôte : c'est la porte des VM. Son WAN est branché sur le pont `vmbr0`, avec la MAC virtuelle (vMAC) qu'OVH associe à l'IP additionnelle ; pfSense assure ensuite le routage et le filtrage vers chaque VM.

Cinq VLAN séparent les rôles par fonction, et l'hôte Proxmox reste dans son propre réseau (`192.168.100.0/24`), sans adresse dans les VLAN :

| VLAN | Rôle | Accès entrant autorisé |
| :--- | :--- | :--- |
| **DMZ (10)** | Reverse proxy, WAF | Internet via pfSense (ports 80/443 uniquement) |
| **APP (20)** | Serveur web (Apache, PHP) | VLAN DMZ uniquement |
| **DATA (30)** | Base de données | VLAN APP uniquement (port de la base, 3306 pour MariaDB) |
| **MGMT (40)** | Sauvegarde, supervision, poste d'administration | Accès distant via **VPN WireGuard (pfSense)** ou tunnel SSH |
| **SERVICES (50)** | Cache de paquets apt-cacher-ng, seule machine qui sort vers Internet | Les VLAN du lab, sur le port du cache (3142) uniquement |

Les VM n'ont pas d'accès direct à Internet : elles prennent leurs mises à jour auprès du cache du VLAN SERVICES, seul autorisé à sortir, et uniquement vers l'Internet public (ports 80 et 443). Le choix et les tests sont dans [docs/05-cache-apt.md](docs/05-cache-apt.md).

Le plan d'adressage, la place de l'hôte et les règles de filtrage inter-VLAN sont documentés dans [docs/02-reseau-vlan.md](docs/02-reseau-vlan.md).

---

## Détail des composants

* **Firewall / Routeur / DNS — pfSense :** 
  * Filtrage réseau L3/L4, NAT sortant, routage inter-VLAN strict.
  * Serveur **VPN WireGuard** pour l'accès d'administration au LAN, au VLAN MGMT et à l'IHM Proxmox (`:8006`). Un tunnel SSH par clé dédiée reste en secours.
  * Résolveur **Unbound DNS** en mode transmission vers deux résolveurs (celui d'OVH et `1.1.1.1`), avec validation DNSSEC, pour les machines des VLAN. La résolution des noms internes (zone locale) reste à faire. Le réglage et l'incident qui l'a motivé sont décrits dans [docs/04-hardening.md](docs/04-hardening.md).

* **Reverse Proxy & Edge Security (VLAN DMZ) :** 
  * **Traefik :** Gestion SSL/TLS automatique (Let's Encrypt), routage dynamique vers les conteneurs/VMs internes.
  * **WAF + CrowdSec :** Inspection applicative HTTP (L7) et blocage collaboratif des IP malveillantes.

* **Serveur Web (VLAN APP) :** 
  * Apache + PHP, VirtualHosts nommés. L'application hébergée reste à choisir.

* **Base de données (VLAN DATA) :** 
  * MariaDB à ce stade, accessible uniquement depuis le VLAN APP. Le moteur sera confirmé quand l'application sera choisie : certaines applications imposent PostgreSQL.

---

## Sécurité — défense en profondeur

Plusieurs couches de sécurité indépendantes, chacune répondant à un besoin spécifique :

* **Pare-feu OVH (Edge Network Firewall) :** Filtre grossier, sans état et en IPv4 seulement : il ouvre le SSH et l'interface Proxmox à mon IP et refuse le reste, mais laisse passer les paquets qui ressemblent à des réponses (indicateur ACK, port source 53). Le tri exact est fait ensuite par nftables.
* **pfSense / VLANs :** Isolation réseau L2/L3 et filtrage inter-VLAN strict.
* **nftables (sur l'hôte ; prévu sur chaque VM) :** Pare-feu local filtrant les flux entrants. Sur l'hôte, une table nftables ne laisse passer le SSH et l'interface web que depuis le VPN et mon IP, en IPv4 et en IPv6 : le pare-feu OVH ne filtre que l'IPv4.
* **CrowdSec (prévu) :** Détection d'intrusions et bannissement automatique comportemental.
* **Fail2ban (sur l'hôte) :** Bannissement des IP qui échouent trop de fois à se connecter, avec des durées croissantes pour les récidivistes et un blocage par nftables.
* **WAF (prévu, sur Traefik) :** Filtrage applicatif contre les injections SQL, XSS et failles OWASP Top 10.
* **SSH durci :** Authentification par clé uniquement, mot de passe désactivé, connexion `root` interdite (utilisateur d'administration dédié avec `sudo`), limites sur les tentatives et les redirections de ports, journalisation de la clé utilisée à chaque connexion. La configuration effective est contrôlée avec `sshd -T`, car un fichier de cloud-init peut contredire `sshd_config`.
* **Tunnel SSH par clé dédiée :** Clé sans shell, limitée aux interfaces web de pfSense et de Proxmox.
* **Double authentification (TOTP) :** Sur l'interface web de Proxmox.

Détail des règles de durcissement : [docs/04-hardening.md](docs/04-hardening.md).

---

## Sauvegarde et observabilité

* **Sauvegarde (prévue) :** Règle 3-2-1-1-0 (3 copies, 2 supports, 1 hors site, 1 immuable, 0 erreur après test), via Proxmox Backup Server ou Borgbackup/Restic (choix à faire).
* **Supervision (prévue) :** Prometheus + Grafana + Alertmanager pour les métriques et alertes, logs centralisés.

---

## Limites connues

Cette infrastructure applique les principes de production, mais reste un projet personnel — les limites suivantes sont assumées et documentées plutôt que masquées :

* **Single point of failure physique :** Un seul serveur, aucune haute disponibilité réelle (pas de second nœud Proxmox, pas de cluster, pas de stockage partagé type Ceph).
* **Pas de redondance géographique :** En dehors de la copie de sauvegarde hors site.
* **Pas de haute disponibilité de pfSense :** la VM démarre avec l'hôte, mais ne redémarre pas seule si elle plante.
* **Accès d'administration lié à mon IP :** Mon IP à la maison n'est pas fixe. Le VPN WireGuard, qui vérifie une clé et non mon IP, est mon accès de repli. Pour le SSH et le port 8006 directs, la règle du pare-feu OVH est mise à jour à la main quand mon IP change, et la console du manager OVH (SOL) sert d'accès de secours.

Ces écarts avec une architecture pleinement HA sont volontairement documentés : ils indiquent précisément ce qu'il faudrait ajouter à l'échelle d'une vraie production (second nœud physique, cluster, stockage partagé).

---

## Documentation complète

* [docs/00-installation-proxmox.md](docs/00-installation-proxmox.md) — installation de Proxmox sur le serveur dédié OVHcloud et accès initial par tunnel SSH.
* [docs/02-reseau-vlan.md](docs/02-reseau-vlan.md) — plan d'adressage des VLAN, place de l'hôte, flux autorisés entre VLAN et mise en œuvre.
* [docs/03-pfsense.md](docs/03-pfsense.md) — installation de pfSense, sas NAT temporaire, accès à la GUI, bascule sur l'IP additionnelle. Le pas-à-pas complet est dans [docs/03-pfsense-pas-a-pas.md](docs/03-pfsense-pas-a-pas.md).
* [docs/04-hardening.md](docs/04-hardening.md) — sécurité : pare-feu OVH, SSH, tunnel, double authentification, secours.
* [docs/05-cache-apt.md](docs/05-cache-apt.md) — mises à jour des VM sans sortie vers Internet : VLAN SERVICES et cache apt-cacher-ng.
* [docs/06-adr-migration-ovh.md](docs/06-adr-migration-ovh.md) — pourquoi ce projet succède à la version lab (8 Go RAM) et ce qui a changé.

---

## Stack technique

* **Hyperviseur :** Proxmox VE 9
* **Réseau & Sécurité :** pfSense (Unbound DNS, WireGuard)
* **Reverse Proxy & WAF :** Traefik, Coraza WAF, CrowdSec
* **Web & Data :** application à choisir : la pile (serveur web, PHP, moteur de base de données) en découle
* **Système :** Debian, nftables, OpenSSH durci, Fail2ban, apt-cacher-ng
* **Supervision & Sauvegarde :** Prometheus, Grafana, Proxmox Backup Server / Borgbackup

---

## Roadmap

* [x] Retrait du sas NAT temporaire
* [x] Pont VLAN-aware, quatre VLAN et règles de base dans pfSense
* [x] VLAN SERVICES et cache de paquets pour les mises à jour des VM
* [ ] Choix et déploiement de l'application hébergée (VLAN APP et DATA)
* [ ] VPN site-à-site vers une seconde machine (Windows Server / Active Directory)
* [ ] Automatisation de la configuration (Ansible)
* [ ] Provisioning des ressources OVH via Terraform
* [ ] Tests de restauration de sauvegarde documentés

---

## Auteur & Contact

* **GitHub :** [chellala-cloud](https://github.com/chellala-cloud)
* **LinkedIn :** [amina-hamza33](https://www.linkedin.com/in/amina-hamza33)
* **Projet :** Conçu et documenté dans le cadre de mon portfolio technique Systems & Networks.
