# Cache de paquets : un VLAN SERVICES et une VM apt-cacher-ng

**Fait : en place et testé de bout en bout sur une VM (VM 200).** Les points non testés sont marqués ⚠.

Cette page décrit comment les VM du lab font leurs mises à jour sans avoir de sortie vers Internet : elles passent par une VM de cache, seule autorisée à sortir vers Debian. Le plan d'adressage et les autres règles entre VLAN sont dans [02-reseau-vlan.md](02-reseau-vlan.md).

## Le problème

Les VM des VLAN DMZ, APP et DATA doivent se mettre à jour. La règle d'origine les autorisait à joindre `deb.debian.org` et `security.debian.org` par un alias de noms d'hôtes (`MIROIRS_DEBIAN`). Or `deb.debian.org` est servi par un réseau de diffusion de contenu (Fastly) dont les adresses changent. pfSense résout l'alias de son côté, la VM résout le nom du sien, et les deux peuvent obtenir des adresses différentes. Résultat constaté : `apt update` échoue par délai dépassé, et le journal de pfSense montre un blocage sur l'interface APP vers une adresse `151.101.x.x` absente de l'alias.

## Les options étudiées

| Option | Décision | Raison |
|---|---|---|
| Ouvrir les ports 80 et 443 vers tout Internet | Écartée | Une sortie web large est le chemin classique de l'exfiltration de données et des ordres d'un pirate : le HTTPS sortant ressemble au trafic ordinaire |
| Squid sur pfSense | Écartée | Netgate déclare les paquets Squid, SquidGuard et LightSquid dépréciés, à cause de failles non corrigées en amont |
| **VM de cache dédiée (apt-cacher-ng)** | **Retenue** | Une seule machine, sans données, sort vers Debian ; les autres VM ne parlent qu'à elle |

## Architecture retenue

| Élément | Valeur |
|---|---|
| VLAN | 50, nommé `SERVICES`, étiquette C-Tag (0x8100) sur l'interface du LAN de pfSense |
| Réseau | `10.10.50.0/24`, passerelle pfSense `10.10.50.1` |
| VM de cache | VM 210 `cache-apt`, adresse fixe `10.10.50.10` |
| Port du cache | TCP 3142 (confirmé par `ss -tlnp`) |
| Alias pfSense | `CACHE_APT` = `10.10.50.10` |

Le VLAN 50 s'ajoute aux quatre VLAN existants. Son interface est ajoutée au groupe d'interfaces `LAB`, et son réseau à l'alias `RESEAUX_LAB`.

```
 VM 200 (APP, 10.10.20.x) ──TCP 3142──> pfSense ──> VM 210 cache-apt (SERVICES, 10.10.50.10)
                                                        │
                                                        └──TCP 80/443──> pfSense ──> Internet (miroirs Debian)
```

## Les flux

| De | Vers | Port | Rôle |
|---|---|---|---|
| VLAN du groupe `LAB` (règle sur l'onglet `LAB`) | `CACHE_APT` | TCP 3142 | les VM demandent leurs paquets au cache |
| `CACHE_APT` (onglet `SERVICES`) | tout sauf `RESEAUX_PRIVES` | `PORTS_WEB` | le cache télécharge chez Debian |

Le `!` devant `RESEAUX_PRIVES` signifie « tout sauf » : la règle ne mène qu'à l'Internet public, jamais au lab. Les deux règles sont journalisées.

## Mise en place de la VM 210

1. Clone complet (`--full`) du modèle Debian 13 (VM 9000). Une copie complète est indépendante du modèle, contrairement à un clone lié.
2. Réseau : `net0` sur `vmbr101` avec `tag=50`, adresse et passerelle fixées par cloud-init, démarrage avec l'hôte (`onboot 1`).
3. Disque agrandi à 20 Go (`qm resize 210 scsi0 20G`). Contrôle sur la VM : `df -h /` affiche 20 Go.
4. Installation : `sudo apt install apt-cacher-ng`. À la question « Allow HTTP tunnels through Apt-Cacher NG », réponse **non** (voir plus bas).
5. Contrôle : `sudo ss -tlnp | grep 3142` montre le cache à l'écoute, en IPv4 et en IPv6.

## Réglage des clients

Sur chaque VM cliente, un fichier de réglage d'apt envoie les requêtes http vers le cache :

```
Acquire::http::Proxy "http://10.10.50.10:3142";
```

Ce fichier est `/etc/apt/apt.conf.d/01cache`. Il ne concerne que les dépôts en http.

### Le point des miroirs en HTTPS

L'image Debian 13 du modèle déclare ses miroirs en HTTPS, dans `/etc/apt/mirrors/debian.list` et `debian-security.list`. Le cache refuse alors la requête avec le message « ask the admin to allow HTTPS tunnels ». Je les ai passés en http, en gardant l'ancienne adresse en commentaire.

**Ce que ce choix change.** L'intégrité des paquets reste garantie, car apt vérifie la signature de chaque liste et de chaque paquet. En revanche, le trajet n'est plus chiffré : un observateur peut voir quels paquets sont téléchargés. Le trafic concerné est celui d'une seule machine sans données, vers des serveurs publics. Le fichier `backends_debian.default` du cache ne contient qu'une adresse en http (`ftp.debian.org/debian`) : le cache va donc déjà chercher chez Debian en http, sans HTTPS.

⚠ Non testée : une variante où la VM parle en http au cache et le cache en HTTPS à Debian. Le manuel d'apt-cacher-ng indique que le HTTPS vers l'extérieur dépend d'une option de compilation, non vérifiée pour le paquet Debian 13 (version 3.7.5-1).

## Tests réalisés

| Test | Résultat |
|---|---|
| SSH vers la VM 210 par le VPN WireGuard | réussi |
| `getent hosts deb.debian.org` sur la VM 210 | réussi |
| `apt update` sur la VM 210 (sortie vers Debian) | réussi |
| `curl` depuis la VM 200 vers la page de rapport du cache | HTTP 200 |
| `apt update` sur la VM 200 à travers le cache | réussi |
| Même test, règle `MIROIRS_DEBIAN` désactivée | réussi : la VM 200 n'a plus besoin des miroirs |

## Ce qui s'est mal passé

**Le SSH vers la VM 210 était refusé.** Le journal de pfSense montrait un refus par défaut de `10.6.0.2` vers `10.10.50.10:22`. Cause : le réseau `10.10.50.0/24` n'était pas dans l'alias `RESEAUX_LAB`, alors que la règle SSH du VPN y renvoie. Corrigé en l'ajoutant avec son masque `/24`. Piège rappelé : sans masque, pfSense ne retient qu'une adresse seule.

**Le DNS de la VM 210 ne répondait pas.** Le journal montrait un refus vers `10.10.50.1` sur le port 53. Cause : l'interface `SERVICES` n'était pas membre du groupe `LAB`, donc elle n'héritait d'aucune règle de base (DNS, heure). Corrigé en l'ajoutant au groupe. **Leçon** : une règle posée sur l'onglet d'un groupe ne s'applique qu'aux interfaces membres ; vérifier l'appartenance avant de chercher ailleurs.

## Limites connues

- Le cache ne sert que les machines qui utilisent apt (Debian, et Ubuntu si ses serveurs sont ajoutés en sortie). Les images de conteneurs (Docker Hub) et les paquets Python ne passent pas par lui ; un registre miroir serait un chantier à part.
- Les tunnels HTTPS sont refusés : seuls les dépôts en http sont servis.
- La sortie du cache vers Debian reste exposée au problème des adresses changeantes de Fastly. Il ne touche qu'une machine, sans données, mais n'est pas réglé définitivement.
- ⚠ L'écoute du cache en IPv6 n'est pas testée. Je ne la crois pas exploitable, la VM n'ayant pas de route IPv6, mais je ne l'ai pas démontré.
- ⚠ Je n'ai pas vérifié que la VM 200 a été servie depuis la copie du cache : les statistiques du cache n'ont pas été lues, et le journal n'a rien montré. Seul le test avec la règle des miroirs désactivée le suggère.

## Reste à faire

- Laisser la règle `MIROIRS_DEBIAN` désactivée quelques jours, puis la supprimer.
- Régler le client apt sur les futures VM de DMZ et de DATA, et sur le modèle si ce réglage doit être commun.
