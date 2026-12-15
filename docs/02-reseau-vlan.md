# Réseau interne : VLAN et règles entre VLAN

**Conception faite, mise en œuvre en cours.** Le pont est en mode VLAN et les cinq VLAN sont créés et assignés dans pfSense, avec les règles de base. Une première VM tourne dans le VLAN APP, et un cache de paquets dans le VLAN SERVICES sert ses mises à jour. Cette page fixe le plan d'adressage, la place de l'hôte et les flux autorisés ; l'état de chaque étape est dans le tableau « Mise en œuvre ».

## Principe : un VLAN par rôle, pas par application

Je découpe le réseau selon ce que fait une machine (entrée, application, données, administration), et non selon l'application qu'elle héberge. L'application est un paramètre : je peux la changer sans redessiner le réseau. Le moteur de base de données n'est lui aussi qu'un port à autoriser entre deux VLAN.

## Plan d'adressage

| VLAN | Rôle | Réseau | Passerelle (pfSense) |
|---|---|---|---|
| (sans étiquette) | Réseau hyperviseur : l'hôte Proxmox, le LAN de pfSense | `192.168.100.0/24` | `192.168.100.1` |
| **10** | DMZ : reverse proxy, WAF | `10.10.10.0/24` | `10.10.10.1` |
| **20** | APP : serveur web | `10.10.20.0/24` | `10.10.20.1` |
| **30** | DATA : base de données | `10.10.30.0/24` | `10.10.30.1` |
| **40** | MGMT : sauvegarde, supervision, poste d'administration | `10.10.40.0/24` | `10.10.40.1` |
| **50** | SERVICES : services d'infrastructure, dont le cache de paquets (`10.10.50.10`) | `10.10.50.0/24` | `10.10.50.1` |
| (VPN) | WireGuard, mon PC | `10.6.0.0/24` | pfSense `10.6.0.1` |

L'identifiant du VLAN est aussi le troisième octet de son réseau : `10.10.<id>.0/24`. Les plages ne chevauchent ni le réseau hyperviseur ni celui du VPN.

## Où vit l'hôte Proxmox

L'hôte reste dans son propre réseau, `192.168.100.0/24`, et **n'a aucune adresse dans les VLAN**. Je ne le place pas dans MGMT, alors que ma première version du README l'y mettait.

| | Hôte dans son réseau | Hôte dans MGMT |
|---|---|---|
| Un flux vers l'hôte | passe par pfSense : une règle explicite par flux | reste dans le même VLAN : **aucun filtrage** par pfSense |
| Si Grafana est compromis | il ne joint l'hôte que sur les ports autorisés | il est à un pas de l'hôte, seul nftables l'arrête |
| Déplacer l'hôte | rien à faire | nouvelle adresse sur l'hôte, règles du VPN, de nftables et de Fail2ban à refaire, risque de couper mon accès |

Le coût est de quelques règles de plus entre MGMT et le réseau hyperviseur, visibles et documentées. L'accès à l'hôte par le SSH direct, l'interface web et le tunnel passe par `vmbr0` et ne dépend pas de pfSense : si pfSense tombe, je garde la main.

## Ce que contient MGMT

| Service | Rôle | Flux |
|---|---|---|
| Proxmox Backup Server | sauvegarde des VM (règle 3-2-1-1-0) | l'hôte lui envoie les sauvegardes (port 8007) |
| Prometheus, Grafana, Alertmanager | métriques et alertes | Prometheus interroge chaque machine (port 9100) et l'API de Proxmox (8006) |
| Journaux centralisés (facultatif) | regrouper les logs des VM | les VM envoient leurs logs vers MGMT |
| Poste d'administration (facultatif) | Ansible, rebond SSH | SSH vers les autres VLAN |

Ce tableau liste des **services**, pas des machines : MGMT est un VLAN, qui peut contenir une ou plusieurs VM. Ce qui n'est pas décidé : le nombre de VM et leur mémoire (32 Go partagés avec pfSense et les autres VLAN), l'outil de sauvegarde (le README parle de Proxmox Backup Server ou de Borgbackup et Restic), l'outil de journaux centralisés, et le canal des alertes. Pour que Prometheus interroge une machine, il faut aussi installer sur elle un agent (`node_exporter`, port 9100 par défaut) : c'est un service de plus **sur chaque machine**, pas seulement dans MGMT.

**Flux non encore prévus :** l'accès de mon PC, par le VPN, aux interfaces web de MGMT (tableaux de bord, interface de sauvegarde) demande une règle sur l'onglet `WireGuard` et les `AllowedIPs` du client ; une notification d'alerte vers l'extérieur (courriel, messagerie) demande une sortie que les règles de base n'autorisent pas.

## Flux entre VLAN : tout est refusé par défaut

| De | Vers | Autorisé | Port |
|---|---|---|---|
| Internet | DMZ | oui | 80 et 443 |
| DMZ | APP | oui | le port de l'application |
| APP | DATA | oui | le port de la base (3306 pour MariaDB, 5432 pour PostgreSQL) |
| MGMT | tous les VLAN | oui, en initiateur | SSH, exportateurs de métriques (9100) |
| MGMT | réseau hyperviseur | oui, en initiateur | 9100 et 8006 (supervision) |
| Réseau hyperviseur (hôte) | MGMT | oui, en initiateur | 8007 (sauvegarde) |
| VPN (`10.6.0.2`) | VLAN et réseau hyperviseur | oui | SSH, interface de l'hôte (8006), interface de pfSense |
| VLAN du groupe `LAB` (DMZ, APP, DATA, MGMT) | cache de paquets (`10.10.50.10`, VLAN SERVICES) | oui | TCP 3142 |
| Cache de paquets | Internet, sauf `RESEAUX_PRIVES` | oui | TCP 80 et 443 |
| DMZ, APP, DATA | Internet | **non** : les mises à jour passent par le cache | |
| **DMZ, APP, DATA** | **réseau hyperviseur** | **non** | |
| Tout le reste | | non | |

Cette règle est ce qui ferme l'hôte aux futures VM : une VM d'un VLAN ne peut atteindre `192.168.100.2` qu'en traversant pfSense, qui refuse. nftables sur l'hôte est la seconde barrière, au cas où pfSense serait mal configuré.

## Un flux entre l'hôte et un VLAN demande plusieurs modifications

L'hôte a une route par défaut vers OVH, et une seule route spéciale : celle du VPN (`10.6.0.0/24` via pfSense). Pour joindre un VLAN, ou lui répondre, il faut lui en donner une. nftables, de son côté, n'accepte aujourd'hui sur `vmbr101` que les connexions venant du VPN.

| Sens | Règle pfSense | nftables de l'hôte | Route sur l'hôte |
|---|---|---|---|
| **VLAN vers hôte** (supervision qui interroge l'hôte) | sur l'onglet **du VLAN concerné**, jamais sur le groupe `LAB` : une règle du groupe s'appliquerait aux quatre VLAN | une règle sur `vmbr101`, avec le réseau du VLAN en source et les ports voulus | vers ce réseau, via `192.168.100.1` |
| **hôte vers VLAN** (envoi des sauvegardes) | sur l'onglet `LAN`, par où le trafic de l'hôte entre dans pfSense | rien : la table ne filtre que le trafic entrant, et les réponses passent par `established` | la même route |

La route s'ajoute comme celle du VPN, dans `/etc/network/interfaces`, pour survivre à un redémarrage. Exemple pour MGMT, à poser le jour où ce VLAN existera :

```
post-up   ip route replace 10.10.40.0/24 via 192.168.100.1 dev vmbr101
post-down ip route del 10.10.40.0/24 via 192.168.100.1 dev vmbr101
```

Je ne l'ajoute que pour MGMT : les autres VLAN n'ont aucune raison de parler à l'hôte, et l'absence de route est une barrière de plus. Avant et après, `ip route get 10.10.40.5` montre le chemin réel : d'abord la passerelle d'OVH par `vmbr0`, ensuite `192.168.100.1` par `vmbr101`.

## État actuel du réseau de l'hôte, avant la mise en œuvre

![Les bridges de l'hôte : vmbr0 porte l'IP publique, vmbr101 le réseau privé, sans VLAN](img/06b-proxmox-network.png)

- `vmbr0`, relié à la carte `eno1`, porte l'IP publique de l'hôte (IPv4 et IPv6) et la passerelle d'OVH.
- `vmbr101` est le réseau privé `192.168.100.2/24`, sans port physique : c'est le réseau de transit de l'hôte et le LAN de pfSense.
- La colonne « VLAN aware » est à `No` pour les deux bridges : aucun VLAN n'existe encore. C'est l'état de départ de la mise en œuvre.
- La seconde carte, `eno2`, est inactive.

## Mise en œuvre

| Étape | État |
|---|---|
| 1. nftables sur l'hôte : fermer les ports 22 et 8006 aux sources autres que le VPN et mon IP | **fait**, voir `04-hardening.md` |
| 2. Passer `vmbr101` en mode VLAN, sans toucher à l'adresse de l'hôte | **fait**, détaillé ci-dessous |
| 3. Dans pfSense : créer les VLAN 10 à 50 sur l'interface LAN, les assigner, leur donner leur passerelle | VLAN créés et assignés ; passerelles de APP (`10.10.20.1`) et SERVICES (`10.10.50.1`) **faites et testées** avec une VM |
| 4. Écrire les règles entre VLAN, en refus par défaut, puis les tester une à une | règles de base, SSH du VPN et flux du cache **faits et testés**, flux de l'application **à faire** |
| 5. Créer les VM, chacune avec une étiquette de VLAN sur son interface, des clés SSH seules, Fail2ban et un pare-feu local | en cours : VM 200 dans le VLAN 20 (DNS, heure et `apt update` par le cache **testés**), VM 210 `cache-apt` dans le VLAN 50 ; Fail2ban et pare-feu local des VM **à faire** |

### Étape 2 : le bridge `vmbr101` en mode VLAN

**Pourquoi.** Un bridge Linux ordinaire fait suivre toutes les trames partout. En mode « VLAN aware », il lit l'étiquette de chaque trame et applique des règles par port : c'est ce qui sépare réellement les VLAN. Le port de pfSense, sans étiquette, devient un *trunk* qui voit tous les VLAN ; une future VM avec `tag=20` n'appartient qu'au VLAN 20. L'adresse de l'hôte (`192.168.100.2`) et le trafic de pfSense, sans étiquette, restent dans le VLAN 1 : rien ne change pour eux.

**La modification.** Deux lignes dans le bloc `vmbr101` de `/etc/network/interfaces` :

```
bridge-vlan-aware yes
bridge-vids 2-4094
```

`bridge-vids` liste les numéros de VLAN acceptés : de 2 à 4094. Le 1 est le réseau sans étiquette, le 4095 est réservé.

**Les filets, avant de toucher à quoi que ce soit.**

- Une copie de l'ancien fichier : `cp -p /etc/network/interfaces /etc/network/interfaces.avant-vlan`.
- Un instantané de la VM pfSense : `qm snapshot 100 avant-vlan`.
- Un script de retour arrière, lancé par une minuterie si je ne confirme pas dans les dix minutes :

```sh
#!/bin/sh
# Retour arriere du bridge vmbr101 (mode VLAN) : remet l'ancien fichier et recharge le reseau
PATH=/usr/sbin:/usr/bin:/sbin:/bin
export PATH
exec >> /var/log/net-rollback.log 2>&1
date
echo "retour arriere demande"
cp -p /etc/network/interfaces.avant-vlan /etc/network/interfaces
ifreload -a
ip link set vmbr101 type bridge vlan_filtering 0
echo "retour arriere termine"
```

Le script est dans `/usr/local/sbin/net-rollback.sh`, propriété de root, droits `700` : un script lancé en root qu'un autre utilisateur pourrait modifier serait une faille. Il remet l'ancien fichier, recharge le réseau, puis éteint explicitement le filtrage par VLAN : certaines versions rechargent la configuration sans réinitialiser cet interrupteur.

**Vérifier sans appliquer.** `diff` montre exactement deux lignes ajoutées. `ifreload -a -n -v` simule le rechargement : il ne parle de VLAN que pour `vmbr101`, les ports de pfSense restent attachés, la route du VPN est rejouée, et le code de sortie est `0`.

**Appliquer, avec le filet armé.**

```bash
systemd-run --on-active=600 --unit=net-rollback /usr/local/sbin/net-rollback.sh
ifreload -a
```

Je teste dans les dix minutes, avec la console du manager OVH ouverte et ma session ouverte : une nouvelle connexion SSH directe, le VPN puis le SSH par le VPN, la GUI de pfSense et celle de Proxmox, `vlan_filtering 1` sur `vmbr101` (`ip -d link show vmbr101`), le ping de l'hôte vers pfSense et la VM 100 en `running`. Tout est réussi : j'annule le filet (`systemctl stop net-rollback.timer`).

### Étape 3 : les VLAN dans pfSense

Dans pfSense, un VLAN est une sous-interface de la carte du LAN : `vtnet1.10` envoie et reçoit sur cette carte les trames étiquetées 10. À ce stade, c'est une simple déclaration, sans adresse ni règle : elle ne change rien au réseau actuel. J'ai pris un instantané de la VM avant de commencer (`qm snapshot 100 avant-vlan-pfsense`).

*Interfaces → Assignments → VLANs → Add*, avec `vtnet1` (celui du LAN, jamais celui du WAN) comme interface parente, le **type d'étiquette C-Tag (0x8100)**, l'étiquette (10, 20, 30, 40, puis 50) et une description. La priorité reste vide.

![Les quatre premiers VLAN créés sur l'interface LAN de pfSense : DMZ, APP, DATA et MGMT (capture prise avant l'ajout du VLAN 50)](img/07-pfsense-vlans.png)

Chaque VLAN est ensuite assigné à une interface (*Interfaces → Assignments*, menu *Available network ports*) : `DMZ`, `APP`, `DATA`, `MGMT` et, plus tard, `SERVICES`. Une interface assignée n'est pas encore active : elle ne sert à rien tant qu'on ne l'a pas activée avec une adresse, qui sera la passerelle des machines du VLAN. Les adresses MAC du WAN et du LAN sont masquées sur la capture.

![Les quatre premiers VLAN assignés à des interfaces de pfSense, à côté du WAN et du LAN (capture prise avant l'ajout du VLAN 50)](img/08-pfsense-interfaces.png)

La liste des ports disponibles ne propose plus que `tun_wg0`, le tunnel WireGuard : il n'est pas assigné comme interface, ses règles se trouvent dans l'onglet *WireGuard*, qui regroupe les interfaces du paquet.

**Le type d'étiquette compte.** pfSense propose *C-Tag (0x8100)* et *S-Tag (0x88A8)*. Le premier est le VLAN standard (802.1Q) que lit le bridge Linux. Le second, dit « QinQ » (802.1ad), sert aux opérateurs qui empilent deux étiquettes : avec lui, pfSense enverrait des trames que le bridge ne reconnaîtrait pas comme le VLAN voulu, et les machines ne communiqueraient pas, sans aucun message d'erreur. Ce champ n'existe pas dans les anciennes versions de pfSense.

### Étape 4 : les règles de base

Une interface sans aucune règle refuse tout : les quatre VLAN sont fermés d'emblée, c'est le « refus par défaut » de la conception. Il ne reste qu'à ouvrir les flux voulus, un par un. pfSense lit les règles de haut en bas, la première qui correspond gagne, et il suit les connexions : si un flux est autorisé dans un sens, la réponse revient sans règle. Une règle se pose sur l'interface par où le trafic **entre** dans pfSense.

**Des alias, pour que les règles se lisent.** Un masque laissé vide désigne une seule adresse, pas un réseau : pour désigner un réseau, je passe donc par un alias qui contient les réseaux avec leur masque.

| Alias | Contenu |
|---|---|
| `RESEAUX_PRIVES` | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` : tout ce qui est privé |
| `RESEAUX_LAB` | les cinq VLAN, `10.10.10.0/24` à `10.10.50.0/24`, chacun avec son masque `/24` |
| `PORTS_WEB` | les ports 80 et 443 |
| `CACHE_APT` | `10.10.50.10`, la VM du cache de paquets |
| `MIROIRS_DEBIAN` | `deb.debian.org` et `security.debian.org` : alias de la première règle de mises à jour, remplacée par le cache |

`RESEAUX_PRIVES` sert à dire « Internet » par exclusion. Il garde les trois blocs, même si le lab n'utilise pas `172.16.0.0/12` : une règle de sortie ne doit autoriser que l'Internet public, et la liste des réseaux privés doit rester complète quand le lab évolue. Sans le bloc `192.168.0.0/16`, une VM pourrait joindre l'hôte (`192.168.100.2`) et pfSense, ce que toute la conception cherche à empêcher.

**Le VPN vers les VM.** Sur l'onglet *WireGuard*, une règle autorise mon PC (`10.6.0.2`) à joindre `RESEAUX_LAB` sur le port 22 : l'administration par SSH, et rien d'autre. Testé : SSH vers la VM 210 du VLAN SERVICES, une fois `10.10.50.0/24` ajouté à l'alias.

**Un groupe d'interfaces pour les règles communes.** Les VLAN ont besoin des mêmes règles de base. Plutôt que de les écrire pour chacun, je crée le groupe `LAB` (*Interfaces → Interface Groups*), qui contient `DMZ`, `APP`, `DATA`, `MGMT` et `SERVICES` : une règle écrite sur son onglet s'applique au trafic qui entre par chacune de ces interfaces. Une interface oubliée dans le groupe n'hérite d'aucune de ces règles : c'est arrivé avec `SERVICES` (voir « Ce qui s'est passé »). Les règles propres à un VLAN iront sur son onglet.

| Règle de l'onglet `LAB` | Source | Destination | Port |
|---|---|---|---|
| DNS vers pfSense | `RESEAUX_LAB` | pfSense lui-même | TCP et UDP 53 |
| NTP vers pfSense | `RESEAUX_LAB` | pfSense lui-même | UDP 123 |
| Paquets par le cache | `RESEAUX_LAB` | `CACHE_APT` | TCP 3142 |
| ~~Mises à jour Debian~~ (désactivée, remplacée par le cache) | `RESEAUX_LAB` | `MIROIRS_DEBIAN` | `PORTS_WEB` |

Sur l'onglet `SERVICES`, une seule règle propre à ce VLAN : `CACHE_APT` vers tout sauf `RESEAUX_PRIVES`, ports `PORTS_WEB`. C'est la seule machine du lab qui sort vers Internet. Les deux règles du cache sont journalisées. Le détail est dans [05-cache-apt.md](05-cache-apt.md).

![Les trois règles de base de l'onglet LAB : DNS, NTP et mises à jour (capture prise avant le passage au cache)](img/09-pfsense-regles-lab.png)

**Un cache de paquets plutôt que tout Internet.** Une VM compromise qui peut ouvrir n'importe quelle connexion HTTPS vers Internet peut aussi sortir des données ou recevoir des ordres. C'est le moindre privilège appliqué à la sortie : les VM ne sortent pas du tout. Elles demandent leurs paquets à une VM de cache (apt-cacher-ng, VLAN SERVICES), seule machine autorisée à joindre Internet, sur les ports 80 et 443.

Ma première règle autorisait les VM à joindre directement les miroirs de Debian, par un alias de noms (`MIROIRS_DEBIAN`). Elle a échoué en pratique : `deb.debian.org` est servi par un réseau de diffusion de contenu dont les adresses changent, pfSense et la VM résolvaient le nom chacun de leur côté, et `apt update` sur la VM 200 restait bloqué vers une adresse absente de l'alias. Le raisonnement, les options écartées et les tests sont dans [05-cache-apt.md](05-cache-apt.md).

**Ce qui n'est pas ouvert.** Les VM ne peuvent ni joindre l'hôte, ni la GUI de pfSense, ni les autres VLAN (à part le port 3142 du cache) : tout cela n'a aucune règle, donc reste refusé.

**Testé depuis la VM 200 (VLAN APP).** Résolution DNS par pfSense (`getent hosts deb.debian.org`), synchronisation de l'heure (`timedatectl`) et `apt update` à travers le cache, avec la règle `MIROIRS_DEBIAN` désactivée : tout réussit.

### Ce qui s'est passé

**Un chemin faux dans le premier script.** J'avais écrit `/usr/sbin/ip`, alors que `ip` est dans `/usr/bin/ip`. La ligne aurait échoué sans bruit, et l'extinction du filtrage n'aurait jamais eu lieu. J'ai corrigé en fixant le `PATH` au début du script : il ne dépend plus d'un chemin deviné, ni de l'environnement dans lequel la minuterie le lance. C'est aussi une précaution de sécurité pour un script lancé en root : seuls des dossiers appartenant à root figurent dans la liste.

**`ifreload` introuvable pour un utilisateur ordinaire.** `command -v ifreload` ne répondait rien : sur Debian, `/usr/sbin` n'est pas dans le `PATH` d'un utilisateur ordinaire. L'outil est bien installé, et `sudo` le trouve.

**SSH refusé vers la VM du cache.** Le journal de pfSense montrait un refus par défaut de `10.6.0.2` vers `10.10.50.10:22`. La règle SSH du VPN vise `RESEAUX_LAB`, qui ne contenait pas encore `10.10.50.0/24`. Corrigé en l'ajoutant à l'alias, avec son masque `/24` : sans masque, pfSense ne retient qu'une adresse seule.

**DNS muet sur la VM du cache.** Le journal montrait un refus vers `10.10.50.1` sur le port 53. L'interface `SERVICES` n'était pas membre du groupe `LAB` : elle n'héritait d'aucune règle de base. Corrigé en l'ajoutant au groupe. **Leçon** : une règle posée sur l'onglet d'un groupe ne s'applique qu'à ses membres ; vérifier l'appartenance avant de chercher ailleurs.

## Points ouverts

- L'application de démonstration : Agora Project est écarté. À choisir parmi des candidats liés au projet professionnel (un service de documents, un outil de gestion de parc et de tickets). Elle suit l'architecture, et non l'inverse. Son choix fixe le moteur de base de données, donc le port entre APP et DATA.
- Le DNS interne (Unbound sur pfSense) pour résoudre les noms des VM.
