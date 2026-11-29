# TP Avancés Routing : routage statique, DHCP et relais, NAT/PAT, ACL

###### tags: `GIT` `PNETLab` `Cisco` `IOL` `Routage statique` `DHCP` `Relais DHCP` `NAT` `PAT` `ACL`

> **Geneva Institute of Technology · CFC informaticien · Cours réseau**
> Étudiant : **Paul Giocanti** · Énoncé : [TP Avancés Switching et Routing](https://hackmd.io/@Formateur/SyLbZEmJQl), Partie B (TP5 à TP8)
> Plateforme : **PNETLab** (VM fournie par le formateur, dans VMware Workstation), interface web et console HTML5

---

## Sommaire

1. Contexte, environnement et topologie
2. TP5 : routage statique et routes par défaut
3. TP6 : DHCP sur routeur et relais DHCP
4. TP7 : NAT dynamique (PAT) et NAT statique
5. TP8 : listes de contrôle d'accès (ACL)
6. Problèmes rencontrés
7. Tableau de validation
8. À retenir (fiche de révision)

---

## 1. Contexte, environnement et topologie

### 1.1 Objectif général

Les quatre TP de la Partie B partent du **même lab**, construit une seule fois au TP5 : une petite entreprise avec trois réseaux locaux, reliés par trois routeurs en ligne, et une sortie vers un « Internet » simulé. Chaque TP ajoute une couche :

- **TP5** : faire communiquer tous les réseaux grâce à des routes écrites à la main ;
- **TP6** : distribuer automatiquement les adresses IP aux PC (DHCP), y compris dans un réseau éloigné du serveur ;
- **TP7** : faire sortir l'entreprise sur Internet avec une seule adresse publique (PAT), et publier un serveur interne (NAT statique) ;
- **TP8** : contrôler qui a le droit de joindre qui (ACL).

Sigles utilisés dans ce rapport : **LAN** (*Local Area Network*, réseau local d'un site), **ISP** (*Internet Service Provider*, fournisseur d'accès Internet), **VPC** (*Virtual PC*, PC virtuel de PNETLab), **SRV** (le serveur de l'entreprise).

### 1.2 Environnement et écarts avec l'énoncé

| Élément | Énoncé | Réalisé | Pourquoi |
|---|---|---|---|
| Plateforme | PNETLab | **PNETLab**, VM OVA du formateur | Outil imposé par l'énoncé |
| Routeurs | Cisco **c7200** | **Cisco IOL L3** (`L3-ADVENTERPRISEK9-M-15.4-2T`), puis IOL 15.7 pour R3 | Aucune image c7200 n'est présente dans ce PNETLab. IOL L3 est un vrai routeur Cisco IOS : les commandes sont **identiques** (`ip route`, `ip dhcp pool`, `ip nat`, `access-list`). R3 a dû passer en 15.7 (voir § 6) |
| PC | non précisés | **VPCS** | Suffisants pour `ping`, `trace` et `ip dhcp` |
| Serveur interne | non précisé | Nœud **IOL L3** nommé **SRV** | Un VPC ne sait que pinger. Un routeur IOS offre un vrai service (Telnet) à publier au TP7 et à filtrer au TP8 |
| « Internet » | réseau externe simulé | Routeur **ISP** avec une interface `loopback0` en **8.8.8.8** | Une *loopback* est une interface virtuelle, toujours active : elle joue « un site sur Internet » à atteindre |

### 1.3 Topologie et plan d'adressage

```
   VPC1                 VPC2
    | e0/0               | e0/0
   [R1] e0/1 ------ e0/1 [R2] e0/2 ------ e0/2 [R3] e0/0 ------ e0/0 [ISP]  lo0 = 8.8.8.8
         10.0.12.0/30           10.0.23.0/30    | e0/3   203.0.113.0/30
                                                |        (adresses « publiques »)
                                              [SRV] e0/3
```

| Réseau | Plage | Adresses |
|---|---|---|
| LAN1 (VPC1) | 192.168.1.0/24 | R1 e0/0 = **.1** · VPC1 = .10 |
| LAN2 (VPC2) | 192.168.2.0/24 | R2 e0/0 = **.1** · VPC2 = .10 |
| LAN3 (SRV) | 192.168.3.0/24 | R3 e0/3 = **.1** · SRV e0/3 = .10 |
| Liaison R1–R2 | 10.0.12.0/30 | R1 e0/1 = .1 · R2 e0/1 = .2 |
| Liaison R2–R3 | 10.0.23.0/30 | R2 e0/2 = .1 · R3 e0/2 = .2 |
| Liaison R3–ISP | 203.0.113.0/30 | R3 e0/0 = .1 · ISP e0/0 = .2 |
| « Internet » | 8.8.8.8/32 | ISP loopback0 |

Règles de lecture :
- **/24** (masque 255.255.255.0) : 254 adresses, pour un réseau de PC. **/30** (masque 255.255.255.252) : 2 adresses seulement, juste assez pour un câble entre deux routeurs.
- Dans chaque LAN, **.1 = le routeur** (la passerelle des PC) et **.10 = la machine**.

Voici le lab construit dans PNETLab, avec les réseaux annotés sur chaque câble :

![Topologie annotée](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-00-topologie.png)

On retrouve les 3 LAN, les 3 liaisons entre routeurs et la sortie publique vers ISP. Ce schéma est le livrable « schéma de la topologie avec les réseaux et les interfaces » du TP5. L'adressage ne change pas jusqu'au TP8.

---

## 2. TP5 : routage statique et routes par défaut

### 2.1 Adresser les routeurs

Chaque routeur reçoit **une adresse par réseau auquel il est branché**. Exemple avec R2, qui touche trois réseaux :

```
hostname R2
no ip domain-lookup
line con 0
 logging synchronous
 exec-timeout 0 0
interface e0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface e0/1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
interface e0/2
 ip address 10.0.23.1 255.255.255.252
 no shutdown
```
- `no ip domain-lookup` : en cas de faute de frappe, le routeur n'essaie plus de traduire le mot en adresse (fini l'attente « Translating… »).
- `logging synchronous` : les messages du routeur ne coupent plus la commande en cours de saisie. `exec-timeout 0 0` : pas de déconnexion automatique (confort de labo, à éviter en production).
- `ip address` + `no shutdown` : une adresse sur le port, puis on l'allume. Sur un routeur, **tous les ports sont éteints par défaut** (`administratively down`).

Les PC reçoivent leur adresse et leur **passerelle**, le routeur à qui ils confient tout ce qui sort de leur réseau : `ip 192.168.1.10/24 192.168.1.1` sur VPC1.

![Interfaces de R2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-01-r2-interfaces.png)

`show ip interface brief` : les trois ports de R2 ont leur adresse et sont **up / up** (allumés et reliés). e0/3 reste down, il n'est relié à rien.

### 2.2 Avant les routes : chaque routeur ne connaît que ses voisins directs

Un routeur connaît automatiquement les réseaux **branchés sur lui** (lignes **C**, *Connected*). Pour tous les autres, il ne sait pas où envoyer. Test depuis VPC1 vers VPC2 :

![Ping avant les routes](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-02-avant-routes.png)

`Destination host unreachable` est renvoyé par **192.168.1.1, c'est-à-dire R1 lui-même** : il ne connaît pas le réseau 192.168.2.0 et jette le paquet.

### 2.3 Les routes statiques et la route par défaut

Une **route statique** est un panneau indicateur posé à la main : `ip route <réseau> <masque> <prochain routeur>`. On ne donne jamais tout le chemin, seulement **le voisin suivant** (*next-hop*). Chaque routeur fait un pas, et le suivant consulte ses propres routes.

La **route par défaut** `ip route 0.0.0.0 0.0.0.0 <voisin>` signifie « pour **tout ce que je ne connais pas**, passe par là ». Elle sert pour Internet, où il est impossible de lister chaque destination.

**R1** (tout est à droite, via R2) :
```
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ip route 192.168.3.0 255.255.255.0 10.0.12.2
ip route 10.0.23.0 255.255.255.252 10.0.12.2
ip route 0.0.0.0 0.0.0.0 10.0.12.2
```

**R2** (LAN1 à gauche, le reste à droite) :
```
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.3.0 255.255.255.0 10.0.23.2
ip route 0.0.0.0 0.0.0.0 10.0.23.2
```

**R3**, le **routeur de bordure** (à la frontière entre l'entreprise et Internet) :
```
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ip route 192.168.2.0 255.255.255.0 10.0.23.1
ip route 10.0.12.0 255.255.255.252 10.0.23.1
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```
- Les trois premières lignes renvoient vers R2 tout ce qui est à gauche.
- La route par défaut vers ISP est la consigne 3 : *route par défaut sur le routeur de bordure vers le réseau externe*.

**ISP** : `ip route 192.168.0.0 255.255.0.0 203.0.113.1`. Un ping a besoin d'un chemin **aller et retour** : sans cette ligne, ISP recevrait les pings mais ne saurait pas où renvoyer la réponse. Cette route est **temporaire** : le vrai Internet ne connaît pas les adresses privées. Elle est retirée au TP7, où le NAT prend le relais.

**SRV** : `ip route 0.0.0.0 0.0.0.0 192.168.3.1`, sa passerelle (R3).

![Table de routage de R3](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-03-r3-table-routage.png)

Lecture de la table de R3, livrable « tableau des routes statiques et de la route par défaut » :

| Code | Signification | Exemple dans la table |
|---|---|---|
| **S\*** | Route statique **par défaut** (l'étoile = candidate par défaut) | `0.0.0.0/0 via 203.0.113.2` |
| **S** | Route **statique** posée à la main | `192.168.1.0/24 via 10.0.23.1` |
| **C** | Réseau **connecté** directement | `10.0.23.0/30 … Ethernet0/2` |
| **L** | Adresse **locale** du routeur sur ce port | `10.0.23.2/32` |
| `[1/0]` | Distance administrative 1 (confiance très élevée d'une route statique) / coût 0 | |

La ligne `Gateway of last resort is 203.0.113.2` confirme la sortie par défaut vers ISP.

### 2.4 Vérifier la connectivité de bout en bout

Depuis VPC1, on teste un réseau interne de chaque type et l'extérieur :

![Pings OK](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-04-pings-ok.png)

VPC2 (LAN2), SRV (LAN3) et 8.8.8.8 (« Internet ») répondent. Le **ttl** (*Time To Live*) baisse de 1 à chaque routeur traversé : `ttl=62` pour VPC2 (64 au départ, 2 routeurs), `ttl=252` pour SRV et ISP (255 au départ pour un routeur Cisco, 3 routeurs). Le ttl permet donc de compter les sauts.

Le `trace` montre l'**itinéraire** exact :

![Traceroute avant la panne](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-05-traceroute-avant.png)

R1 (192.168.1.1) → R2 (10.0.12.2) → R3 (10.0.23.2) → ISP (203.0.113.2). Chaque routeur répond avec l'adresse du port **par lequel le paquet est entré**, d'où 10.0.12.2 pour R2. Le `Destination port unreachable` final n'est pas une erreur : le `trace` de VPCS vise un port fermé exprès, et cette réponse prouve qu'on est arrivé au bout.

### 2.5 Panne d'un lien : pas de reconvergence automatique

On coupe le lien R2–R3 (`shutdown` sur R2 e0/2), seul chemin vers le serveur et Internet :

![Traceroute pendant la panne](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-06-traceroute-panne.png)

Le ping vers 8.8.8.8 reçoit `Destination host unreachable` **de 10.0.12.2 (R2)**, et le `trace` s'arrête à R2. Le paquet fait donc tout le trajet jusqu'à R2 pour rien.

Pendant ce temps, la table de R1 :

![Routes de R1 inchangées](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-07-r1-routes-inchangees.png)

R1 affiche **toujours** `S 192.168.3.0/24 via 10.0.12.2` et `S* 0.0.0.0/0 via 10.0.12.2`. R2 a bien retiré ses routes qui passaient par son port éteint, mais **il n'a prévenu personne** : en routage statique, les routeurs n'échangent aucune information. R1 continue d'envoyer le trafic vers une impasse.

On rallume le lien (`no shutdown`) :

![Rétablissement](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-08-retablissement.png)

La séquence complète tient sur un écran : trace avant, panne, puis ping de nouveau OK. Le service revient **uniquement grâce à l'action de l'administrateur**.

**Pourquoi le routage statique ne s'adapte pas à une panne :** une route statique est un panneau fixe. Chaque routeur ne voit que l'état de **ses propres câbles** et ne communique rien aux autres. Si un lien tombe plus loin, les autres routeurs ne l'apprennent jamais. Il faudrait un **routage dynamique** (par exemple **OSPF**, *Open Shortest Path First*) : les routeurs s'échangent en permanence l'état des liens et recalculent seuls un autre chemin, s'il en existe un. Le statique reste adapté aux petits réseaux simples et stables, ou aux routes par défaut vers un fournisseur.

---

## 3. TP6 : DHCP sur routeur et relais DHCP

Le **DHCP** (*Dynamic Host Configuration Protocol*) distribue automatiquement à chaque PC son adresse, son masque, sa passerelle et son **DNS** (*Domain Name System*, l'annuaire qui traduit un nom comme « google.com » en adresse IP).

### 3.1 Le serveur DHCP sur R1

```
ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp excluded-address 192.168.2.1 192.168.2.9
ip dhcp pool LAN1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
ip dhcp pool LAN2
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
```
- `excluded-address .1 .9` : ces adresses sont réservées à l'infrastructure (routeurs, imprimantes, serveurs) et **ne seront jamais distribuées**. C'est la consigne 2.
- `ip dhcp pool` : une réserve d'adresses, une par réseau.
- `network` : la plage distribuée (adresse **du réseau** + masque). `default-router` : la passerelle donnée aux PC. `dns-server` : le DNS donné aux PC.

Plan des plages :

| Pool | Plage distribuée | Exclues | Passerelle | DNS |
|---|---|---|---|---|
| LAN1 | 192.168.1.10 → .254 | 192.168.1.1 → .9 | 192.168.1.1 | 8.8.8.8 |
| LAN2 | 192.168.2.10 → .254 | 192.168.2.1 → .9 | 192.168.2.1 | 8.8.8.8 |

### 3.2 Le relais DHCP sur R2

Un PC sans adresse envoie sa demande en **broadcast** (un message à tout son réseau). Or **un routeur ne fait jamais passer un broadcast** d'un réseau à l'autre : la demande de VPC2 s'arrêterait à R2, et R1 ne l'entendrait jamais. On configure donc R2 comme **relais** :

```
interface e0/0
 ip helper-address 10.0.12.1
```
- Sur le port côté LAN2, R2 transforme chaque demande DHCP entendue en message **adressé directement** au serveur 10.0.12.1 (R1). C'est la consigne 3.

VPC1 n'a pas besoin de relais : le serveur (R1) est branché sur son propre réseau et entend directement son broadcast.

### 3.3 Les PC obtiennent leur adresse

Sur chaque VPC, `ip dhcp` remplace l'adresse fixe par une adresse reçue automatiquement :

![VPC1 en DHCP](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-01-vpc1-dhcp.png)

VPC1 reçoit **192.168.1.11** avec la passerelle 192.168.1.1. **DORA** résume l'échange DHCP : **D**iscover (le PC cherche un serveur), **O**ffer (le serveur propose une adresse), **R**equest (le PC l'accepte), **A**ck (le serveur confirme). Le double D signifie que le PC a renvoyé sa demande une fois.

![VPC2 en DHCP via le relais](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-02-vpc2-dhcp.png)

VPC2 reçoit **192.168.2.11** d'un serveur situé dans **un autre réseau** : le relais fonctionne.

Pourquoi **.11** et pas .10 ? Avant de donner une adresse, le serveur vérifie par un ping qu'elle est libre. Les PC avaient encore leur ancienne adresse fixe .10 : R1 l'a vue occupée (log `%DHCPD-4-PING_CONFLICT: DHCP address conflict: server pinged 192.168.1.10`) et a pris la suivante. C'est une protection contre les conflits d'adresses. Après un redémarrage du lab, les PC ont bien reçu .10.

### 3.4 Vérifier les baux, la passerelle et le DNS

![Baux sur R1](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-03-baux-r1.png)

`show ip dhcp binding` liste les **baux** (le « contrat de location » d'une adresse, à durée limitée) : 192.168.1.11 et 192.168.2.11, avec l'adresse matérielle (MAC) de chaque PC et l'expiration à 24 h. C'est le livrable « liste des baux attribués ». Aucune adresse entre .1 et .9 n'a été attribuée.

![Paramètres reçus par VPC2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-04-vpc2-show-ip.png)

`show ip` sur VPC2 : adresse et masque `192.168.2.11/24`, passerelle `192.168.2.1`, **DNS `8.8.8.8`**, et **DHCP SERVER `10.0.12.1`** (R1, joint grâce au relais). Les quatre informations exigées par la validation sont bien reçues.

### 3.5 Renouvellement du bail

![Renouvellement](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-05-renouvellement.png)

`ip dhcp -r` (*renew*) demande la prolongation du bail : le PC conserve **la même adresse**, parce que le serveur le reconnaît à sa MAC.

---

## 4. TP7 : NAT dynamique (PAT) et NAT statique

Les adresses 192.168.x.x sont **privées** : réservées aux réseaux internes, elles ne sont jamais acheminées sur Internet. Le **NAT** (*Network Address Translation*) permet au routeur de bordure de **remplacer l'adresse privée** d'un paquet par son **adresse publique** avant de l'envoyer vers Internet, puis de faire l'inverse au retour. C'est ce que fait une box à la maison.

### 4.1 Sans NAT, Internet ne sait pas répondre

On retire d'ISP la route temporaire vers 192.168.0.0/16 : ISP se comporte désormais comme le vrai Internet.

![Ping sans NAT](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp7-01-sans-nat.png)

`timeout` : le ping **arrive** chez ISP, mais ISP ne sait pas où renvoyer la réponse vers 192.168.1.11, une adresse qu'il ne connaît pas. À distinguer de `unreachable`, où un routeur répond explicitement qu'il ne connaît pas le chemin. Ici, personne ne répond.

### 4.2 Le PAT sur R3

Le **PAT** (*Port Address Translation*, aussi appelé NAT *overload*) fait sortir **tous les PC avec la même adresse publique**. Le routeur les distingue grâce à un numéro de port.

```
interface e0/2
 ip nat inside
interface e0/3
 ip nat inside
interface e0/0
 ip nat outside
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface e0/0 overload
```
- `ip nat inside` sur e0/2 (vers R2, donc LAN1 et LAN2) et e0/3 (vers SRV) : l'**intérieur**, l'entreprise. `ip nat outside` sur e0/0 : l'**extérieur**, Internet. C'est la consigne 1.
- `access-list 1 permit 192.168.0.0 0.0.255.255` : la liste de **qui a le droit d'être traduit**, toutes les adresses 192.168.x.x. Le `0.0.255.255` est un *masque générique* (*wildcard*) : 0 = ce chiffre doit correspondre, 255 = n'importe quelle valeur.
- `ip nat inside source list 1 interface e0/0 overload` : les adresses de la liste 1 sont remplacées par **l'adresse de e0/0** (203.0.113.1), partagée par tous grâce à `overload`. C'est la consigne 2.

![Ping avec NAT](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp7-02-avec-nat.png)

Le même ping répond maintenant : ISP voit arriver un paquet de **203.0.113.1**, son voisin direct, et sait y répondre. R3 re-traduit la réponse vers VPC1.

![Table NAT](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp7-03-table-nat.png)

`show ip nat translations` :

| Colonne | Valeur | Signification |
|---|---|---|
| Inside local | 192.168.1.10:xxxxx | La **vraie** adresse de VPC1, dans l'entreprise |
| Inside global | **203.0.113.1**:xxxxx | L'adresse avec laquelle il **sort** sur Internet |
| Outside local / global | 8.8.8.8 | La destination sur Internet |

Internet ne voit jamais 192.168.1.10, seulement 203.0.113.1.

### 4.3 Publier le serveur interne (NAT statique)

Depuis Internet, personne ne peut joindre 192.168.3.10. On publie donc un **service** du serveur sur l'adresse publique de R3 : c'est une **redirection de port**, comme l'ouverture d'un port sur une box. Le service choisi est **Telnet** (port TCP 23, accès à distance en ligne de commande).

Sur SRV, on autorise les connexions Telnet :
```
line vty 0 4
 password <mot-de-passe-labo>
 login
 transport input telnet
```
- `line vty 0 4` : les 5 lignes d'accès à distance (*virtual terminal*). `password` + `login` : un mot de passe est demandé. `transport input telnet` : Telnet est accepté.

Sur R3, la traduction statique :
```
ip nat inside source static tcp 192.168.3.10 23 interface e0/0 23
```
- Toute connexion qui arrive de l'extérieur sur **l'adresse de e0/0, port 23** est renvoyée vers **192.168.3.10, port 23**. Contrairement au PAT, cette correspondance est **fixe et permanente**. C'est la consigne 3.

Test depuis l'extérieur : ISP, qui joue Internet, se connecte à l'adresse **publique** de l'entreprise.

![Telnet depuis ISP](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp7-04-telnet-depuis-isp.png)

`telnet 203.0.113.1` → `Open`, demande du mot de passe, puis invite **`SRV>`** : le serveur interne est joignable depuis l'extérieur à l'adresse publiée. Le `% No password set` après `enable` est normal : sans mot de passe *enable* configuré, IOS interdit par sécurité de passer en mode privilégié à distance. Ce n'était pas nécessaire pour prouver l'accès.

### 4.4 Plusieurs connexions simultanées

VPC1 et VPC2 lancent chacun un ping continu (`ping 8.8.8.8 -t`), puis on relit la table sur R3 :

![Table NAT avec deux PC](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp7-05-table-nat-multi.png)

| Inside local (PC réel) | Inside global (vu d'Internet) |
|---|---|
| 192.168.**1**.10:**37020** (VPC1) | 203.0.113.1:**37020** |
| 192.168.**2**.10:**37020** (VPC2) | 203.0.113.1:**1024** |

Les deux PC sortent avec **la même adresse publique**. Ils ont choisi au même moment le même identifiant, 37020 : si R3 l'avait gardé pour les deux, il ne saurait plus à qui rendre chaque réponse. Il a donc **renuméroté** les connexions de VPC2 (1024, 1025, 1026…). C'est ainsi que des centaines de PC peuvent partager une seule adresse publique. La correspondance statique du serveur (`tcp 203.0.113.1:23 ↔ 192.168.3.10:23`) reste présente en permanence dans la table.

Tableau des traductions :

| Type | Intérieur | Extérieur | Durée |
|---|---|---|---|
| Dynamique (PAT) | 192.168.0.0/16 (tous les LAN) | 203.0.113.1 + port variable | Créée à chaque connexion, effacée après inactivité |
| Statique | 192.168.3.10 TCP 23 (SRV) | 203.0.113.1 TCP 23 | Permanente |

---

## 5. TP8 : listes de contrôle d'accès (ACL)

Une **ACL** (*Access Control List*) est une liste de règles « autorisé / interdit » appliquée sur un port de routeur. Le routeur compare chaque paquet aux lignes **de haut en bas** et applique **la première qui correspond**. Toute ACL se termine par un **refus implicite** (*deny implicite*) invisible : ce qui n'est autorisé par aucune ligne est bloqué.

### 5.1 Connectivité de base, avant l'ACL

![Avant l'ACL](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-01-avant-acl.png)

VPC1 joint le serveur, et le serveur joint VPC1 : sans ACL, tout passe dans les deux sens. C'est la consigne 1.

### 5.2 La politique de sécurité

Consigne : *un réseau peut consulter le serveur de l'autre, mais l'inverse est bloqué*.

| Flux | Décision |
|---|---|
| LAN1 → SRV (une demande) | ✅ autorisé |
| SRV → LAN1 (la **réponse** à une demande de LAN1) | ✅ autorisé |
| SRV → LAN1 (une **nouvelle** connexion à l'initiative du serveur) | ❌ bloqué |
| Tout le reste (LAN2, Internet, NAT) | ✅ inchangé |

**Pourquoi cette politique, concrètement :** LAN1 représente les postes des employés (comptabilité, RH, fichiers sensibles). Le serveur, lui, a été **publié sur Internet** au TP7 : c'est la machine la plus exposée de l'entreprise, donc la première qui risque d'être compromise. Si un attaquant en prend le contrôle, il ne doit pas pouvoir **rebondir** vers les postes des employés (*mouvement latéral*). Les employés continuent d'utiliser le serveur normalement, mais le serveur ne peut pas ouvrir de connexion vers eux. C'est le principe d'une **DMZ** (*zone démilitarisée*, la zone des serveurs exposés à Internet) : on entre dans la DMZ, la DMZ n'entre pas chez les employés. Image : au guichet, le client pose sa question et le guichetier répond, mais le guichetier ne va pas chez le client.

```
   LAN1 (employés) ──── demande ───►  SRV (LAN3, publié sur Internet)
                    ◄─── réponse ────            ✅
                    ◄─ nouvelle connexion ─      ❌ bloquée sur R3 e0/3 (entrée)
```

### 5.3 Choix du type et de l'emplacement de l'ACL

- **Type : ACL étendue.** Une ACL **standard** ne regarde que l'**adresse source** : elle ne pourrait que bloquer tout le trafic venant de LAN3, réponses comprises, et VPC1 ne pourrait plus consulter le serveur. Une ACL **étendue** regarde la source, la destination, le protocole et le type de message : elle sait laisser passer une **réponse** tout en refusant une **initiative**.
- **Emplacement : R3, port e0/3, en entrée.** Règle Cisco : une ACL étendue se place **au plus près de la source** du trafic à bloquer. La source, c'est LAN3 : le trafic interdit est jeté dès son entrée dans le routeur, sans traverser le réseau pour rien. Comme l'ACL vise précisément LAN3 → LAN1, elle ne gêne aucun autre flux.

### 5.4 Configuration

```
ip access-list extended LAN3-VERS-LAN1
 permit icmp 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255 echo-reply
 permit tcp 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255 established
 deny ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
 permit ip any any
interface e0/3
 ip access-group LAN3-VERS-LAN1 in
```
Format d'une ligne : **action** + **protocole** + **source** + **destination** + précision éventuelle.
- Ligne 10, `permit icmp … echo-reply` : LAN3 peut envoyer des **réponses de ping** à LAN1.
- Ligne 20, `permit tcp … established` : LAN3 peut envoyer du TCP à LAN1 **uniquement dans une connexion déjà ouverte**, donc uniquement pour répondre.
- Ligne 30, `deny ip …` : tout autre trafic de LAN3 vers LAN1 est refusé, donc toute nouvelle connexion.
- Ligne 40, `permit ip any any` : tout le reste passe. Sans cette ligne, le refus implicite bloquerait **tout** le trafic du serveur (vers LAN2, vers Internet…).
- `ip access-group … in` : l'ACL filtre le trafic **qui entre** dans R3 par e0/3.

![Configuration de l'ACL](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-00-acl-config.png)

`show access-lists` : l'ACL étendue a ses 4 lignes dans l'ordre (10 à 40), la première se terminant bien par `echo-reply`. La « Standard IP access list 1 » au-dessus est celle du TP7 : elle ne filtre rien, elle désigne seulement les adresses à traduire par le NAT.

### 5.5 Tests

**Le serveur tente de joindre LAN1 :**

![SRV vers LAN1 bloqué](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-02-srv-vers-lan1-bloque.png)

`U.U.U`, 0 %. Un **`U`** (*unreachable*) est le message « interdit par l'administrateur » renvoyé par R3 ; les `.` viennent de ce qu'IOS limite l'envoi de ces messages (un sur deux). Le ping du serveur est une **demande** (*echo*), pas une réponse : il ne correspond ni à la ligne 10 ni à la ligne 20 (TCP), et tombe sur la **ligne 30, deny**.

**LAN1 consulte le serveur :**

![LAN1 vers SRV autorisé](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-03-lan1-vers-srv-ok.png)

5 réponses sur 5 : la demande de VPC1 n'est pas filtrée (elle entre dans R3 par e0/2), et la réponse du serveur est autorisée par la ligne 10.

**Le serveur joint LAN2 :**

![SRV vers LAN2 autorisé](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-04-srv-vers-lan2-ok.png)

Sur le même écran : vers LAN1 `U.U.U` (bloqué), vers LAN2 `!!!!!` (autorisé par la ligne 40). L'ACL ne protège que LAN1, comme le demande la politique, sans couper le reste du réseau.

**Le routage et le NAT fonctionnent toujours :**

![Routage intact](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-05-routage-ok.png)

VPC1 joint toujours 8.8.8.8 : routage statique et NAT du TP7 ne sont pas affectés par l'ACL.

Tableau des tests :

| # | Flux | Attendu | Obtenu | Ligne de l'ACL |
|---|---|---|---|---|
| 1 | SRV → VPC1 (ping) | ❌ bloqué | ❌ `U.U.U` 0 % | 30 deny |
| 2 | VPC1 → SRV (ping) | ✅ autorisé | ✅ 5/5 | réponse via 10 |
| 3 | SRV → VPC2 (ping) | ✅ autorisé | ✅ 5/5 | 40 permit any |
| 4 | VPC1 → 8.8.8.8 (Internet) | ✅ autorisé | ✅ 5/5 | non concerné (n'entre pas par e0/3) |

### 5.6 Effet sur les compteurs et sur le routage

![Compteurs de l'ACL](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-06-compteurs-acl.png)

Chaque ligne indique combien de paquets elle a interceptés (`matches`) :
- **Ligne 10 (5 matches)** : les 5 réponses du serveur aux pings de VPC1.
- **Ligne 20 (aucun match)** : aucun échange TCP n'a été testé depuis LAN1. La ligne est prête pour un vrai service (web, Telnet) consulté par les employés.
- **Ligne 30 (5 matches)** : les 5 pings du serveur vers LAN1, refusés.
- **Ligne 40 (5 matches)** : les 5 pings du serveur vers LAN2, autorisés.

Les compteurs prouvent que chaque règle a joué son rôle, et ils servent en exploitation à vérifier qu'une ACL est réellement utilisée.

**Effet sur les protocoles de routage :** ce lab utilise uniquement des routes statiques. Aucun message de routage ne circule entre les routeurs, et l'ACL ne peut donc pas perturber le routage. Avec un protocole dynamique comme OSPF, les routeurs s'échangent des messages *hello* (adresse multicast 224.0.0.5) : une ACL trop large (par exemple un `deny ip any any` sans exception) les bloquerait, le voisinage OSPF tomberait et les routes disparaîtraient. D'où les deux bonnes pratiques appliquées ici : des règles **précises** (source et destination exactes), et un `permit ip any any` final pour ne pas déclencher le refus implicite sur le reste du trafic.

---

## 6. Problèmes rencontrés

| Problème | Cause | Solution / leçon |
|---|---|---|
| Pas de routeur c7200 dans PNETLab | Image absente du PNETLab fourni | Routeurs **IOL L3** : mêmes commandes IOS. Le réflexe : l'invite au démarrage dit `Router>` pour un routeur, `Switch>` pour un switch |
| ISP refusait `ip address` (`Invalid input`) | Nœud créé avec l'image **L2** (switch, invite `Switch>`) | Nœud arrêté, image passée en L3, *wipe* (effacement de la mémoire du nœud), redémarrage |
| Question « initial configuration dialog » au démarrage | Assistant de configuration d'IOS sur un routeur vierge | Répondre `no` et configurer à la main |
| R1 renommé « R2 » | Config de R2 tapée dans l'onglet console de R1 | Corrigée sur R1, puis R2 configuré. Toujours vérifier l'**invite** avant de taper |
| `ip address` + masque refusés sur R2 | Masque tapé sur une ligne séparée | Adresse et masque sur la **même ligne** |
| `ip route 0.0.0.0.0.0.0.0` refusé | Espaces manquants | Format `ip route <réseau> <masque> <next-hop>`, trois éléments séparés |
| `conf t` refusé | Session en mode utilisateur (`>`) | `enable` pour passer en mode privilégié (`#`) |
| Pool DHCP LAN2 incomplet | `network 192.168.2.1` saisi sans masque, et `default-router` oublié | Pool corrigé : `network 192.168.2.0 255.255.255.0` + `default-router 192.168.2.1` |
| VPC reçoivent .11 au lieu de .10 | Le serveur DHCP a pingé .10, encore occupée par l'ancienne adresse fixe (`PING_CONFLICT`) | Comportement normal de protection contre les conflits |
| Console de R3 figée après `ip nat inside` (deux fois) | Plantage de la console de l'image IOL 15.4 au démarrage du moteur NAT. R3 routait toujours (ping depuis R2 OK) | R3 passé sur l'image **IOL 15.7**. Le changement d'image a remis R3 à zéro : configuration retapée |
| `% 10.0.23.0 overlaps with Ethernet0/2` sur R3 | Adresse 10.0.23.2 tapée par erreur sur e0/3 | Un routeur refuse deux ports dans le même réseau. Bonne adresse (192.168.3.1) appliquée |
| `enable` refusé en Telnet sur SRV | Aucun mot de passe *enable* configuré : IOS bloque l'accès privilégié à distance | Normal ; l'accès `SRV>` suffit pour prouver la publication |
| Première ACL trop permissive | `echo-reply` tapé sur une ligne séparée : la ligne 10 autorisait **tout** l'ICMP de LAN3 vers LAN1 | ACL supprimée (`no ip access-list extended …`) et retapée, chaque règle sur une seule ligne, vérifiée avec `show access-lists` |

---

## 7. Tableau de validation

| TP | Critère de l'énoncé | Résultat | Preuve |
|---|---|---|---|
| 5 | Chaque poste atteint tous les réseaux internes et le réseau externe | ✅ VPC2, SRV et 8.8.8.8 joignables depuis VPC1 | tp5-04, tp5-05 |
| 5 | Expliquer pourquoi le statique ne s'adapte pas à une panne | ✅ R1 garde ses routes vers un lien mort (§ 2.5) | tp5-06, tp5-07, tp5-08 |
| 6 | Les postes obtiennent adresse, masque, passerelle et DNS | ✅ via le serveur local (VPC1) et via le relais (VPC2) | tp6-01, tp6-02, tp6-04 |
| 6 | Les adresses exclues ne sont jamais attribuées | ✅ baux en .11 (puis .10), aucun entre .1 et .9 | tp6-03 |
| 7 | Les postes internes sortent avec l'adresse publique | ✅ Inside global 203.0.113.1 pour VPC1 et VPC2 | tp7-02, tp7-03, tp7-05 |
| 7 | Le serveur interne est joignable depuis l'extérieur | ✅ `telnet 203.0.113.1` depuis ISP → `SRV>` | tp7-04 |
| 8 | Flux autorisés passent, flux refusés bloqués | ✅ 4 tests conformes, compteurs cohérents | tp8-02 à tp8-04, tp8-06 |
| 8 | La politique n'interrompt pas le routage | ✅ Internet et NAT toujours fonctionnels | tp8-05 |

---

## 8. À retenir (fiche de révision)

**Routage**
- Un routeur connaît seulement ses réseaux **connectés (C)**. Pour les autres : une **route statique (S)** `ip route <réseau> <masque> <next-hop>`, ou une **route par défaut (S\*)** `ip route 0.0.0.0 0.0.0.0 <next-hop>`.
- Une route indique **le prochain routeur**, jamais tout le chemin. Il en faut **dans les deux sens** (aller et retour).
- Vérifier : `show ip route`, `show ip interface brief`, `ping`, `traceroute` (`trace` sur VPCS). Le ttl compte les routeurs traversés.
- Le statique **ne réagit pas aux pannes** : les routeurs ne se parlent pas. Le dynamique (OSPF) recalcule seul.

**DHCP**
- `ip dhcp excluded-address` (réserver), `ip dhcp pool` + `network` / `default-router` / `dns-server`.
- Échange **DORA** : Discover, Offer, Request, Ack. La demande est un broadcast, que les routeurs ne transmettent pas : `ip helper-address <serveur>` sur le port côté clients d'un autre réseau.
- Vérifier : `show ip dhcp binding` (baux), `show ip` (sur le VPC).

**NAT**
- `ip nat inside` / `ip nat outside` : l'entreprise et Internet.
- **PAT** : `access-list 1 permit …` + `ip nat inside source list 1 interface <sortie> overload` → tout le monde sort avec une seule adresse publique, distingué par le port.
- **NAT statique** : `ip nat inside source static tcp <IP privée> <port> interface <sortie> <port>` → publier un service interne.
- Vérifier : `show ip nat translations` (Inside local = vraie adresse, Inside global = adresse publique).
- `timeout` = personne ne répond ; `unreachable` = un routeur répond qu'il ne connaît pas le chemin.

**ACL**
- Lecture **de haut en bas**, première ligne qui correspond, **refus implicite** à la fin → penser au `permit ip any any` si on ne veut bloquer qu'un flux précis.
- **Standard** = source seule, à placer près de la destination. **Étendue** = source, destination, protocole, à placer **près de la source**.
- Toujours penser aux **deux sens** : laisser passer les réponses (`echo-reply`, `established`) quand on bloque les initiatives.
- Vérifier : `show access-lists` (compteurs `matches`). Une ligne mal tapée se corrige en supprimant puis en retapant l'ACL.
