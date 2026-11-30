# TP Avancés Switching et Routing (TP1 à TP8)

###### tags: `GIT` `PNETLab` `Cisco` `IOL` `STP` `RSTP` `Rapid PVST+` `EtherChannel` `LACP` `Port-security` `BPDU Guard` `Root Guard` `DHCP Snooping` `Routage statique` `DHCP` `NAT` `PAT` `ACL`

> **Geneva Institute of Technology · CFC informaticien · Cours réseau**
> Étudiant : **Paul Giocanti** · Énoncé : [TP Avancés Switching et Routing](https://hackmd.io/@Formateur/SyLbZEmJQl) (Partie A : TP1 à TP4 · Partie B : TP5 à TP8)
> Plateforme : **PNETLab** (VM fournie par le formateur, dans VMware Workstation), interface web et console HTML5

---

## Sommaire

**Partie A : Commutation (lab de 3 switchs IOL L2)**

- A1. Contexte, environnement et topologie
- A2. TP1 : STP et RSTP
- A3. TP2 : Rapid PVST+ et répartition de charge par VLAN
- A4. TP3 : EtherChannel LACP et effet sur STP
- A5. TP4 : sécurité de la commutation
- A6. Journal des événements de blocage

**Partie B : Routage (lab de routeurs IOL L3)**

- B1. Contexte, environnement et topologie
- B2. TP5 : routage statique et routes par défaut
- B3. TP6 : DHCP sur routeur et relais DHCP
- B4. TP7 : NAT dynamique (PAT) et NAT statique
- B5. TP8 : listes de contrôle d'accès (ACL)

**Synthèse**
- C1. Problèmes rencontrés
- C2. Tableau de validation
- C3. À retenir (fiche de révision)

---

# Partie A : Commutation (TP1 à TP4)

## A1. Contexte, environnement et topologie


### A1.1 Objectif général

Les quatre TP de la Partie A partent du **même lab** : trois switchs reliés en **triangle**, donc avec une boucle physique volontaire, et deux PC virtuels. On y fait évoluer la configuration d'un TP à l'autre :

- **TP1** : casser la boucle avec STP, puis accélérer la reprise avec RSTP ;
- **TP2** : avoir un arbre différent par VLAN pour utiliser tous les câbles ;
- **TP3** : regrouper plusieurs câbles en un seul lien logique (EtherChannel) ;
- **TP4** : protéger les ports contre les PC inconnus, les switchs pirates et les faux serveurs DHCP.

### A1.2 Environnement et écarts avec l'énoncé

| Élément | Énoncé | Réalisé | Pourquoi |
|---|---|---|---|
| Plateforme | PNETLab (ou GNS3) | **PNETLab**, VM OVA du formateur dans VMware Workstation | Outil cité en premier par l'énoncé et fourni par le formateur |
| Switchs | Cisco vIOS-L2 | **Cisco IOL L2** (16 ports Ethernet, `e0/0` à `e3/3`) | Le lab fourni utilisait déjà des switchs IOL L2. On a gardé le même modèle sur les 3 switchs pour rester homogène (un SW3 en vIOS a été essayé puis remplacé, voir § A7) |
| PC | non précisés | **VPCS** (PC virtuels de PNETLab) | Suffisants pour `ping` et `ip dhcp` |
| TP3 : nombre de liens | 8 liens minimum | **8 câbles posés, 4 agrégés** | IOL L2 refuse plus de 4 ports par EtherChannel (`Channel group limit reached`, § A4.3) |
| Faux serveur DHCP (TP4) | non précisé | Nœud **IOL L2** nommé **PIRATE** (seule image IOL disponible) | Un switch IOS sait aussi jouer le serveur DHCP via son interface VLAN |

### A1.3 Topologie

```
            VPC1 (192.168.10.101)              VPC2 (192.168.10.102)
                 | e1/0                              | e1/0
               [SW1] e0/0 -------------------- e0/0 [SW2]
            root VLAN 1 et 10   (TP3 : + Po1)   root VLAN 20
                 e0/1 \                          / e0/1
                       \                        /
                   e0/0 \                      / e0/1
                          ------- [SW3] -------
```

| Lien | Équipement A | Port | Équipement B | Port | Rôle |
|---|---|---|---|---|---|
| L1 | SW1 | e0/0 | SW2 | e0/0 | Inter-switch (triangle) |
| L2 | SW1 | e0/1 | SW3 | e0/0 | Inter-switch (triangle) |
| L3 | SW2 | e0/1 | SW3 | e0/1 | Inter-switch (triangle) |
| L4 | VPC1 | eth0 | SW1 | e1/0 | Accès |
| L5 | VPC2 | eth0 | SW2 | e1/0 | Accès |
| L6 à L13 | SW1 | 8 ports | SW2 | 8 ports | Ajoutés au TP3 (EtherChannel) |
| L14 | PIRATE | e0/0 | SW2 | e1/1 | Ajouté au TP4 (faux DHCP) |

Adressage : un seul réseau `192.168.10.0/24`. Adresses MAC des switchs, utiles pour lire les sorties STP : **SW1 = `aabb.cc00.0100`**, **SW2 = `aabb.cc00.0200`**, **SW3 = `aabb.cc00.0300`**.

Voici le lab construit dans PNETLab avant le premier test :

![Topologie PNETLab](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-00-topologie.png)

On voit les trois switchs en triangle et les deux PC, chacun relié à un switch différent. Tous les équipements sont démarrés (triangle vert).

Avant de toucher au STP, on vérifie que les deux PC se joignent :

![Ping VPC1 vers VPC2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-00b-ping-vpc.png)

Les 5 pings reviennent : le câblage et l'adressage sont bons, et toute panne observée ensuite viendra bien de ce qu'on teste.

---

## A2. TP1 : STP et RSTP


### A2.1 Démontrer l'effet d'une boucle sans STP

Sur IOL L2, le STP est actif par défaut. Pour montrer le problème qu'il résout, on le désactive sur les 3 switchs :

```
no spanning-tree vlan 1
```
- Désactive le Spanning Tree pour le VLAN 1, le seul VLAN utilisé à ce stade. Plus rien ne casse la boucle du triangle.

Avec la boucle active, on relance le ping entre les deux PC :

![Ping pendant la boucle](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-01-boucle-sans-stp-ping.png)

Le ping, qui marchait juste avant, ne passe plus. La première requête ARP (une diffusion, ou *broadcast*) tourne en rond dans le triangle et sature les liens, si bien que les vraies trames n'arrivent plus.

Pour chiffrer la tempête, on regarde le débit d'un port de SW1 alors que personne n'envoie de trafic utile :

![Débit pendant la tempête](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-02-debit-tempete.png)

`show interfaces e0/0 | include rate` affiche **1 047 paquets/s en entrée** et **1 272 paquets/s en sortie** sur un seul port. Ce sont les mêmes trames de diffusion recopiées sans fin : une trame Ethernet n'a pas de durée de vie (pas de TTL comme un paquet IP), donc rien ne l'arrête. C'est la **tempête de broadcast**.

### A2.2 Activer STP et choisir le pont racine

On réactive le STP partout et on impose SW1 comme pont racine :

```
spanning-tree vlan 1                    (sur SW1, SW2 et SW3)
spanning-tree vlan 1 priority 4096      (sur SW1 seulement)
```
- `spanning-tree vlan 1` : réactive le STP sur le VLAN 1.
- `priority 4096` : par défaut, tous les switchs ont la priorité 32768. Le pont racine est celui qui a le **Bridge ID le plus petit** (priorité, puis adresse MAC). Avec 4096, SW1 gagne à coup sûr, au lieu d'un switch choisi au hasard par sa MAC. La priorité se règle uniquement par pas de 4096.

![STP réactivé sur SW1](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-02b-stp-reactive-sw1.png)

Les deux commandes passent sans erreur sur SW1. SW2 et SW3 ne reçoivent que `spanning-tree vlan 1`.

Trente secondes plus tard, on vérifie l'élection sur SW1 :

![SW1 est le pont racine](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-03-sw1-root.png)

La ligne **« This bridge is the root »** confirme le choix. La priorité affichée est **4097** = 4096 + 1 : Cisco ajoute le numéro du VLAN à la priorité (*extended system ID*, noté `sys-id-ext`). Tous les ports du root sont **Desg FWD**, car un root ne bloque jamais aucun de ses ports.

Puis sur SW2 et SW3, pour remplir le tableau des rôles :

![Rôles sur SW2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-04-sw2-roles.png)

SW2 atteint le root par **Et0/0 (Root FWD)**, au coût 100 ; son port Et0/1, vers SW3, est **Desg FWD**.

![Rôles sur SW3](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-05-sw3-roles.png)

SW3 atteint le root par **Et0/0 (Root FWD)**. Son port **Et0/1, vers SW2, est Altn BLK** : c'est le port qui casse la boucle.

### A2.3 Tableau des ports (STP 802.1D)

| Switch | Port | Vers | Rôle | État |
|---|---|---|---|---|
| SW1 (root) | e0/0 | SW2 | Designated | Forwarding |
| SW1 (root) | e0/1 | SW3 | Designated | Forwarding |
| SW2 | e0/0 | SW1 | **Root** | Forwarding |
| SW2 | e0/1 | SW3 | Designated | Forwarding |
| SW3 | e0/0 | SW1 | **Root** | Forwarding |
| SW3 | e0/1 | SW2 | **Alternate** | **Blocking** |

**Pourquoi le port bloqué est sur SW3, et pas sur SW2 ?** SW2 et SW3 sont tous les deux à un coût de 100 du root. Sur le câble SW2–SW3, il faut donc les départager. Le STP prend le **Bridge ID le plus petit** : à priorité égale (32769), c'est la MAC qui tranche. SW2 (`…0200`) a une MAC plus petite que SW3 (`…0300`), donc SW2 garde son port Designated et c'est SW3 qui bloque.

### A2.4 Convergence en STP classique (802.1D)

Test : ping continu de VPC1 vers VPC2 (`ping 192.168.10.102 -t`), puis coupure du lien SW1–SW2 :

```
interface e0/0      (sur SW1)
shutdown
```
- `shutdown` éteint le port, ce qui revient à débrancher le câble SW1–SW2. Le trafic doit alors passer par SW3, dont le port est bloqué.

![Convergence STP 802.1D](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-06-convergence-stp.png)

Le ping s'arrête au seq 74 et revient au seq 98, soit **24 timeouts**. Dans VPCS, un timeout prend environ 2 secondes (1 s d'attente de la réponse, puis 1 s avant le ping suivant). La coupure dure donc **environ 48 secondes**, ce qui correspond à la théorie :

| Étape | Durée | Ce qui se passe |
|---|---|---|
| Max Age | 20 s | SW2 ne reçoit plus de BPDU du root et attend que l'info enregistrée expire |
| Listening | 15 s | Le port de SW3 écoute les BPDU pour vérifier qu'il ne crée pas de boucle |
| Learning | 15 s | Le port apprend les adresses MAC, sans encore transmettre |
| **Total** | **≈ 50 s** | Puis le port passe en Forwarding |

(Image composée de deux écrans : les timeouts seq 80 à 83, entre les deux, sont indiqués par une ligne grise.)

### A2.5 Passage en RSTP (rapid-pvst)

```
spanning-tree mode rapid-pvst           (sur SW1, SW2 et SW3)
```
- Passe le switch en **RSTP** (802.1w). Les switchs ne se contentent plus d'attendre des minuteurs : ils se mettent d'accord directement entre voisins (mécanisme *proposal/agreement*). Sur Cisco, `rapid-pvst` veut dire RSTP avec un arbre par VLAN.

![SW3 en RSTP](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-07-sw3-rstp.png)

La ligne affiche désormais **`protocol rstp`** au lieu de `ieee`. Mais la colonne **Type** affiche **`Shr`** (lien partagé) sur SW3 : le RSTP n'est rapide que sur un lien **`P2p`** (point à point). Sur un lien partagé, il retombe sur les minuteurs. Les ports en **LRN** (Learning) sur les ports libres en sont le signe. SW1 et SW3 croient leurs liens partagés à cause d'un défaut d'affichage du duplex d'IOL (messages `DUPLEX_MISMATCH`, voir § A7). On corrige à la main sur SW1 et SW3 :

```
interface range e0/0 - 1
spanning-tree link-type point-to-point
```
- `interface range` applique la commande aux 2 ports d'un coup.
- `link-type point-to-point` force le type P2p, ce qui autorise la négociation rapide.

Premier test de coupure en RSTP :

![RSTP sans PortFast](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-08a-rstp-sans-portfast.png)

On voit encore au moins 9 timeouts, soit au moins 18 secondes : c'est mieux, mais pas « rapide ». **Cause :** quand SW2 change de chemin, le RSTP bloque un instant tous ses autres ports (étape de synchronisation, *sync*) pour éviter une boucle. Chaque port se rallume dès que le voisin répond « d'accord ». Or le port de SW2 vers **VPC2** n'a personne pour répondre, car un PC ne parle pas STP. Ce port retombe donc sur les minuteurs (15 + 15 s). La solution est de déclarer les ports des PC comme **ports de bordure** (*edge ports*), c'est-à-dire **PortFast** :

```
interface e1/0               (sur SW1 et SW2, ports des PC)
spanning-tree portfast
```
- Le port mène à un PC et non à un switch : il passe en Forwarding tout de suite et n'est jamais bloqué par la synchronisation RSTP. Le switch affiche un avertissement : à ne mettre que sur un port relié à un seul hôte, sinon on risque une boucle.

Même test avec PortFast :

![Convergence RSTP avec PortFast](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-08-convergence-rstp.png)

Il n'y a plus que **3 timeouts (seq 76 à 78), soit environ 6 secondes**.

**Pourquoi 6 s et pas moins d'une seconde ?** Dans PNETLab, quand on éteint le port de SW1, SW2 ne voit pas son câble tomber : IOL ne transmet pas la coupure à l'autre bout. SW2 doit donc constater l'absence de **3 BPDU consécutifs** (3 × Hello Time de 2 s = 6 s) avant de réagir. Sur du vrai matériel, le port s'éteint des deux côtés et la bascule RSTP prend moins d'une seconde.

### A2.6 États des ports avant et après la bascule

Après la coupure, on regarde de nouveau SW3 :

![SW3 après la coupure](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp1-09-sw3-apres-coupure.png)

**Et0/1**, qui était **Altn BLK**, est passé **Desg FWD** : le chemin de secours a pris le relais. SW2 atteint maintenant le root en passant par SW3.

| Port de SW3 | Avant la coupure | Après la coupure |
|---|---|---|
| Et0/0 (vers SW1) | Root FWD | Root FWD |
| Et0/1 (vers SW2) | **Altn BLK** | **Desg FWD** |

### A2.7 Relevé des temps de convergence

| Protocole | Réglages | Timeouts | Coupure |
|---|---|---|---|
| STP 802.1D | par défaut | 24 | **≈ 48 s** |
| RSTP | liens `Shr`, sans PortFast | ≥ 9 | ≥ 18 s |
| RSTP | liens `P2p` + PortFast sur les ports PC | **3** | **≈ 6 s** (moins d'une seconde sur du vrai matériel) |

**Différence d'états :** le 802.1D a 5 états (Blocking, Listening, Learning, Forwarding, Disabled). Le RSTP n'en garde que 3 (**Discarding**, Learning, Forwarding) : Blocking, Listening et Disabled ne font rien passer, donc ils sont fusionnés en Discarding. IOS continue d'afficher `BLK` pour un port Discarding. Le RSTP ajoute aussi les rôles **Alternate** (secours vers le root) et **Backup**.

---

## A3. TP2 : Rapid PVST+ et répartition de charge par VLAN


### A3.1 VLAN et trunks

Sur SW1, SW2 et SW3 :

```
vlan 10
vlan 20
interface range e0/0 - 1
switchport trunk encapsulation dot1q
switchport mode trunk
```
- `vlan 10` et `vlan 20` créent les deux VLAN.
- `encapsulation dot1q` choisit la norme 802.1Q pour étiqueter chaque trame avec son numéro de VLAN. IOL gère aussi l'ancien ISL de Cisco, donc il faut préciser la norme avant de passer en trunk.
- `mode trunk` : les liens entre switchs transportent tous les VLAN au lieu d'un seul.

![VLAN et trunks sur SW1](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp2-00-vlans-trunks-sw1.png)

Les commandes passent sans erreur. Les mêmes lignes ont été tapées sur SW2 et SW3.

### A3.2 Un root différent par VLAN

Le principe : SW1 sera root du VLAN 10, SW2 root du VLAN 20, et chacun servira de **root de secours** pour l'autre VLAN (priorité 8192). Sans root de secours, ce serait le switch à la plus petite MAC qui prendrait la place en cas de panne.

```
SW1 :  spanning-tree vlan 10 priority 4096
       spanning-tree vlan 20 priority 8192
SW2 :  spanning-tree vlan 20 priority 4096
       spanning-tree vlan 10 priority 8192
```

![Priorités sur SW1](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp2-01a-priorites-sw1.png)

SW1 accepte 4096 pour le VLAN 10 et 8192 pour le VLAN 20.

![Priorités sur SW2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp2-01b-priorites-sw2.png)

SW2 reçoit les valeurs inverses. On y voit aussi une faute de frappe (`priority 81`), corrigée à la ligne suivante.

### A3.3 Chaque VLAN emprunte un chemin différent

C'est SW3, relié aux deux roots, qui montre le mieux la répartition. VLAN 10 :

![SW3 VLAN 10](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp2-01-sw3-vlan10.png)

Root = **SW1** (priorité 4106 = 4096 + 10, MAC `…0100`). SW3 l'atteint par **Et0/0 (Root FWD)** ; **Et0/1 est Altn BLK**.

VLAN 20 :

![SW3 VLAN 20](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp2-02-sw3-vlan20.png)

Root = **SW2** (priorité 4116 = 4096 + 20, MAC `…0200`). C'est l'inverse : **Et0/1 est Root FWD** et **Et0/0 est Altn BLK**.

| VLAN | Root (secours) | Port Root de SW3 (FWD) | Port bloqué de SW3 | Lien SW1–SW2 |
|---|---|---|---|---|
| 10 | **SW1** (SW2) | Et0/0 → SW1 | Et0/1 | FWD |
| 20 | **SW2** (SW1) | Et0/1 → SW2 | Et0/0 | FWD |

Les deux câbles de SW3 servent donc tous les deux, chacun pour un VLAN, et aucun lien n'est inutilisé. C'est le **partage de charge** permis par un arbre par VLAN (PVST+). Les PC restent dans le VLAN 1 : la répartition des VLAN 10 et 20 est prouvée par les sorties STP.

### A3.4 Panne du root du VLAN 10

On isole SW1 en éteignant ses deux liens vers les autres switchs, ce qui revient pour le réseau à une panne de SW1 :

```
interface range e0/0 - 1      (sur SW1)
shutdown
```

![SW3 VLAN 10 après la panne de SW1](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp2-03-sw3-vlan10-panne.png)

Le nouveau root du VLAN 10 est **SW2** : priorité **8202** (8192 + 10), MAC **`aabb.cc00.0200`**, atteint par **Et0/1**. Le root de secours prévu à l'avance a pris le relais sans aucune action de l'administrateur. Les deux ports de SW3 sont maintenant FWD.

**Méthode pour trouver le root d'un VLAN, sans même taper de commande :**
1. Lister les switchs encore en vie dans ce VLAN (ici SW2 et SW3).
2. Calculer leur priorité : priorité configurée + numéro de VLAN (SW2 : 8192 + 10 = 8202 ; SW3 : 32768 + 10 = 32778).
3. Le plus petit gagne ; en cas d'égalité, c'est la plus petite MAC qui gagne. Ici, SW2.

SW1 a ensuite été rebranché (`no shutdown`).

---

## A4. TP3 : EtherChannel LACP et effet sur STP


### A4.1 Pourquoi un EtherChannel

Si l'on pose 8 câbles entre deux switchs, le STP en bloque 7 pour éviter les boucles : 7 câbles ne servent à rien. Un **EtherChannel** regroupe les câbles en **un seul lien logique** (une interface `Port-channel`). On obtient plus de débit, une tolérance aux pannes, et le STP ne voit qu'un seul lien, donc ne bloque rien. **LACP** (802.3ad) est le protocole standard que les deux switchs utilisent pour négocier ce regroupement ; PAgP est l'équivalent propriétaire Cisco.

### A4.2 Câblage et vérification par CDP

La configuration a d'abord été sauvegardée sur les 3 switchs (`write memory`), car il faut arrêter SW1 et SW2 dans PNETLab pour ajouter des câbles, et une configuration non sauvegardée serait perdue. Huit câbles ont ensuite été tirés entre SW1 et SW2 :

![8 liens entre SW1 et SW2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-00-topologie-8-liens.png)

On voit 8 liens entre SW1 et SW2, mais les étiquettes se chevauchent : impossible de vérifier les ports à l'œil. On utilise donc **CDP** (*Cisco Discovery Protocol*), par lequel chaque équipement annonce à ses voisins son nom et son port :

![show cdp neighbors](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-01-cdp-8-liens.png)

Il y a bien **8 voisins SW2**, mais **2 câbles ne sont pas sur les ports prévus** :

| Prévu | Réellement branché |
|---|---|
| SW1 e2/0 ↔ SW2 e2/0 | SW1 **e0/2** ↔ SW2 **e0/2** |
| SW1 e3/3 ↔ SW2 e3/3 | SW1 **e0/3** ↔ SW2 **e3/3** |

Plutôt que de recâbler, on adapte la liste des ports : un EtherChannel n'exige pas les mêmes numéros de port des deux côtés, seulement que chaque switch regroupe les siens.

### A4.3 Configuration et limite d'IOL

Sur SW1, avec les 8 ports d'abord :

```
interface range e0/2 - 3 , e2/1 - 3 , e3/0 - 2
switchport trunk encapsulation dot1q
switchport mode trunk
channel-group 1 mode active
```
- `channel-group 1` place les ports dans le groupe n°1, ce qui crée l'interface `Port-channel1`.
- `mode active` : le switch **propose** lui-même le regroupement en LACP. En `passive`, il attend qu'on le lui propose. Il faut au moins un côté actif.

![Limite de 4 ports sur IOL](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-02a-limite-iol-4-ports.png)

Le switch répond **`Command rejected (Port-channel1, Et2/3): Channel group limit reached`** au 5ᵉ port. L'image IOL L2 accepte **4 ports au maximum** par EtherChannel. Ce n'est pas une erreur de syntaxe : c'est une limite de l'émulateur. Le TP est donc réalisé avec **4 liens agrégés** ; le principe reste le même avec 8. (Une image vIOS-L2 accepterait peut-être plus de membres ; ce n'a pas été testé faute de temps.)

Configuration finale :

```
SW1 :  interface range e2/3 , e3/0 - 2
       shutdown
       interface port-channel 1
       switchport trunk encapsulation dot1q
       switchport mode trunk

SW2 :  interface range e0/2 , e2/1 - 2 , e3/3
       switchport trunk encapsulation dot1q
       switchport mode trunk
       channel-group 1 mode active
       interface port-channel 1
       switchport trunk encapsulation dot1q
       switchport mode trunk
```
- Les 4 câbles non agrégés sont éteints côté SW1. Sinon, le STP les verrait comme des liens séparés et les bloquerait, ce qui fausserait la preuve que le STP ne voit qu'un lien.
- `interface port-channel 1` est le lien logique. On le passe en trunk comme ses membres.

| Membre | SW1 | SW2 |
|---|---|---|
| 1 | Et0/2 | Et0/2 |
| 2 | Et0/3 | Et3/3 |
| 3 | Et2/1 | Et2/1 |
| 4 | Et2/2 | Et2/2 |

### A4.4 Vérification de l'EtherChannel

![show etherchannel summary](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-02-etherchannel-summary.png)

`Po1(SU)` : **S** pour couche 2, **U** pour en service. Les 4 ports sont marqués **(P)**, c'est-à-dire regroupés dans le canal. LACP a bien négocié avec SW2.

### A4.5 Effet sur STP

![STP vu depuis SW2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-03-stp-voit-po1.png)

Trois éléments le montrent :
- **Port 65 (Port-channel1)** est le port Root de SW2 : le STP traite les 4 câbles comme **un seul port**. Aucune ligne Et0/2, Et2/1… n'apparaît pour ces câbles.
- Le **coût est de 41** au lieu de 100 : plus un lien a de débit, plus son coût STP est bas. Le canal va 4 fois plus vite qu'un câble seul, donc le STP le préfère.
- **Et0/0 est passé Altn BLK** : l'ancien câble simple vers SW1 devient le chemin de secours.

(Et2/3 et Et3/0–2 apparaissent FWD côté SW2 parce qu'IOL ne transmet pas l'extinction des ports d'en face. Ils sont éteints côté SW1, donc aucune boucle n'est possible.)

**Analyse courte :** sans EtherChannel, le STP aurait gardé un seul câble actif et bloqué tous les autres. Avec l'EtherChannel, tous les membres transmettent en même temps, et le STP n'a qu'un seul lien logique à gérer.

### A4.6 Panne d'un membre

On coupe Et0/2 sur SW1 pendant un ping continu :

![Membre coupé](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-04-membre-coupe.png)

Et0/2 passe en **(D)** (down), les 3 autres restent **(P)** et **Po1 reste (SU)** : le canal fonctionne avec 3 câbles au lieu de 4.

Mais le ping s'interrompt :

![Timeouts après une coupure d'un seul côté](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-05a-timeouts-coupure-un-cote.png)

Les timeouts commencent au seq 24. **Cause :** on a éteint Et0/2 côté SW1 seulement, et SW2 ne voit pas son port tomber (même limite d'IOL qu'au TP1). SW2 continue donc à envoyer une partie du trafic, dont les réponses au ping, sur Et0/2, où les paquets sont perdus. LACP finirait par s'en apercevoir, mais seulement après son délai d'expiration (jusqu'à 90 s avec le rythme lent par défaut). Sur du vrai matériel, débrancher un câble éteint le port des deux côtés en même temps. On reproduit donc une vraie coupure en éteignant aussi Et0/2 sur SW2 :

![Le service continue](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp3-05-ping-continue.png)

**15 pings sur 15** passent avec 3 câbles sur 4 : le service continue. Côté STP, rien n'a changé : Po1 est toujours debout, donc il n'y a aucun recalcul de l'arbre. Le switch répartit simplement le trafic sur les membres restants.

---

## A5. TP4 : sécurité de la commutation


### A5.1 Schéma des protections par port

```
            VPC1                                     VPC2
              | e1/0 : Port-security (sticky)          | e1/0 : PortFast, port non fiable (DHCP Snooping)
              |        + PortFast + BPDU Guard         |
            [SW1] ---------- Po1 / e0/0 ------------ [SW2] e1/1 : PIRATE (port non fiable)
     e0/1 : Root Guard                                  Po1 : port de confiance (DHCP Snooping)
              \                                        /
               \---------------- [SW3] ---------------/
                       (e0/1 : test BPDU Guard)
```

| Switch | Port | Relié à | Protection(s) | Contre quoi |
|---|---|---|---|---|
| SW1 | e1/0 | VPC1 | Port-security (max 1, sticky, violation restrict), PortFast, **BPDU Guard** | PC non autorisé ; switch branché sur une prise de bureau |
| SW1 | e0/1 | SW3 | **Root Guard** | Switch qui tente de devenir root |
| SW2 | e1/0 | VPC2 | PortFast, port **non fiable** pour DHCP Snooping | Faux serveur DHCP (VPC2 = victime du test) |
| SW2 | e1/1 | PIRATE | Port **non fiable** pour DHCP Snooping | Faux serveur DHCP |
| SW2 | Po1 | SW1 | Port **de confiance** pour DHCP Snooping | (lien vers le cœur du réseau) |
| SW3 | e0/1 | SW2 | BPDU Guard **pour le test uniquement**, retiré ensuite | — |

### A5.2 Port-security : un PC non autorisé

Pour simuler un PC inconnu sans ajouter d'équipement, on déclare sur le port de VPC1 une **autre** adresse MAC comme seule autorisée. VPC1 devient alors le PC non autorisé.

```
interface e1/0                                       (sur SW1)
switchport mode access
switchport port-security maximum 1
switchport port-security mac-address 0000.1111.2222
switchport port-security violation shutdown
switchport port-security
```
- `mode access` : la port-security ne s'applique qu'à un port d'accès, pas à un trunk.
- `maximum 1` : une seule adresse MAC autorisée sur ce port.
- `mac-address 0000.1111.2222` : la MAC autorisée, qui n'est pas celle de VPC1.
- `violation shutdown` : en cas de MAC inconnue, le port se coupe et passe en **err-disabled**.
- `switchport port-security` active la protection. On la met en dernier pour que le switch n'apprenne pas la MAC de VPC1 avant qu'on ait déclaré la MAC autorisée.

Test : VPC1 envoie un ping.

![Ping bloqué](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-00-ping-bloque.png)

`host (192.168.10.102) not reachable` : VPC1 n'obtient même pas de réponse ARP, car son port a été coupé.

![show port-security](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-01-port-security.png)

Le log **`%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0050.7966.682c on port Ethernet1/0`** apparaît, suivi de `Interface Ethernet1/0, changed state to down`. `show port-security interface e1/0` affiche **Port Status : Secure-shutdown**, **Last Source Address : 0050.7966.682c** (la MAC de VPC1) et **Security Violation Count : 1**. Le port non autorisé est bien désactivé.

**Configuration de production, avec retour de VPC1 :**

```
interface e1/0
no switchport port-security mac-address 0000.1111.2222
switchport port-security mac-address sticky
spanning-tree bpduguard enable
shutdown
no shutdown
```
- `mac-address sticky` : le switch **retient tout seul** la MAC du premier PC branché (VPC1), puis refuse toutes les autres. C'est la pratique courante en entreprise.
- `spanning-tree bpduguard enable` : active le BPDU Guard sur ce port de PC (voir § A5.3).
- `shutdown` puis `no shutdown` : c'est le seul moyen de sortir un port de l'état err-disabled.

![Configuration de SW1 : sticky et Root Guard](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-02b-config-sw1-sticky-rootguard.png)

Le port e1/0 repasse **up** (`changed state to up`) : le trafic légitime de VPC1 est rétabli. Plus bas, le Root Guard est activé sur e0/1 (§ A5.4). Les deux fautes de frappe visibles (`mac-adress`, `spannig-tree`) ont été retapées correctement.

### A5.3 BPDU Guard : un switch branché sur une prise de PC

Un port de PC ne doit **jamais** recevoir de BPDU, puisque seuls les switchs en envoient. Le BPDU Guard coupe le port dès qu'il en reçoit un. Il est appliqué sur les ports d'extrémité (`e1/0`). Pour le tester sans recâbler, on l'active temporairement sur **SW3 e0/1**, qui reçoit justement les BPDU de SW2. On simule ainsi quelqu'un qui branche un switch sur une prise prévue pour un PC.

```
interface e0/1                         (sur SW3, test)
spanning-tree bpduguard enable
```

![BPDU Guard déclenché](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-02-bpdu-guard.png)

Deux logs apparaissent immédiatement : **`%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Et0/1 with BPDU Guard enabled. Disabling port.`** puis **`%PM-4-ERR_DISABLE: bpduguard error detected on Et0/1, putting Et0/1 in err-disable state`**. Le port passe ensuite down. Le test a été annulé avec `no spanning-tree bpduguard enable`, puis `shutdown` / `no shutdown`, et le port est revenu up.

### A5.4 Root Guard : un switch qui veut devenir root

Le Root Guard se place sur les ports par lesquels **un root ne doit jamais apparaître**. Sur Cisco, ce sont les ports désignés du root et des switchs de distribution qui descendent vers les switchs d'accès ; c'est ainsi qu'on lit la consigne « ports menant à la racine ». Ici, on l'applique sur **SW1 e0/1**, vers SW3 :

```
interface e0/1                         (sur SW1)
spanning-tree guard root
```
- Si un BPDU « meilleur » (qui annonce un meilleur root) arrive sur ce port, le port est bloqué au lieu de laisser l'arbre se réorganiser.

Attaque simulée : SW3 se donne la priorité la plus basse possible.

```
spanning-tree vlan 1 priority 0        (sur SW3)
```

![Root Guard déclenché](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-03-root-guard.png)

Le log **`%SPANTREE-2-ROOTGUARD_BLOCK: Root guard blocking port Ethernet0/1 on VLAN0001`** apparaît. `show spanning-tree inconsistentports` affiche **VLAN0001 · Ethernet0/1 · Root Inconsistent**. SW1 reste le root choisi par l'administrateur. Contrairement à l'err-disabled, l'état *Root Inconsistent* se lève **tout seul** dès que les BPDU « meilleurs » cessent : l'attaque a été annulée sur SW3 avec `no spanning-tree vlan 1 priority 0`.

### A5.5 DHCP Snooping face à un faux serveur DHCP

**Principe :** un faux serveur DHCP branché sur le réseau peut distribuer de fausses adresses et une fausse passerelle, ce qui fait passer tout le trafic des PC par lui (attaque de l'homme du milieu). Le **DHCP Snooping** classe les ports en **de confiance** (*trusted*, vers les vrais serveurs DHCP et le cœur du réseau) et **non fiables** (*untrusted*, tous les autres). Les réponses DHCP (OFFER, ACK) qui arrivent sur un port non fiable sont jetées.

**Faux serveur** : nœud IOL nommé **PIRATE** (icône routeur), `e0/0` relié à SW2 `e1/1`. Seule l'image IOL L2 était disponible dans PNETLab : on s'en sert comme serveur DHCP grâce à son **interface VLAN** (une adresse IP virtuelle du switch). Pour un attaquant, n'importe quel petit boîtier capable de répondre en DHCP suffit.

```
interface vlan 1                             (sur PIRATE)
ip address 192.168.10.254 255.255.255.0
no shutdown
ip dhcp pool PIRATE
network 192.168.10.0 255.255.255.0
default-router 192.168.10.254
```
- `interface vlan 1` + `ip address` : PIRATE obtient une adresse dans le réseau des PC.
- `ip dhcp pool PIRATE` crée le serveur DHCP ; `network` donne la plage distribuée (adresse **du réseau** + masque, pas une adresse d'hôte).
- `default-router 192.168.10.254` : PIRATE s'annonce comme passerelle. Tout le trafic des victimes vers l'extérieur passerait par lui : c'est l'attaque de l'homme du milieu.

**Avant la protection** : VPC2 demande une adresse avec `ip dhcp`.

![DHCP pirate avant protection](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-04-dhcp-pirate-avant.png)

`DDORA IP 192.168.10.1/24 GW 192.168.10.254` : les 4 messages DHCP (Discover, Offer, Request, Ack) ont abouti. VPC2 a accepté l'adresse **et la passerelle du pirate**. L'attaque fonctionne.

**Activation du DHCP Snooping sur SW2 :**

```
ip dhcp snooping
ip dhcp snooping vlan 1
interface port-channel 1
ip dhcp snooping trust
```
- `ip dhcp snooping` active la fonction sur le switch ; `vlan 1` l'applique au VLAN des PC.
- `ip dhcp snooping trust` sur Po1 : le lien vers SW1, côté cœur du réseau, est de confiance. Tous les autres ports, dont **e1/1 (PIRATE)**, restent non fiables par défaut.

![show ip dhcp snooping](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-05-dhcp-snooping-config.png)

`Switch DHCP snooping is enabled`, et il est `operational` sur le VLAN 1. Les ports **de confiance** sont Po1 et ses membres (Et2/1, Et2/2, Et3/3), qui héritent du réglage du canal. **Et1/1 (PIRATE) n'apparaît pas** dans la liste : il est non fiable.

**Après la protection** : VPC2 refait `ip dhcp`.

![VPC2 n'obtient plus d'adresse](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-06a-vpc-echec-dhcp.png)

Le premier `ip dhcp` (avant la protection) aboutit (`DDORA`). Le second, après activation du snooping, s'arrête à `DDD` : `Can't find dhcp server`. Les offres du pirate n'arrivent plus.

![Statistiques DHCP Snooping](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-06-dhcp-bloque.png)

Avant le test : tous les compteurs à 0. Après : **Packets Dropped From untrusted ports = 3**. Ce sont les réponses de PIRATE, jetées par SW2 sur le port non fiable e1/1. Ce compteur prouve que c'est bien le DHCP Snooping qui bloque.

> Remarque : un premier essai depuis VPC1 (branché sur SW1) avait aussi échoué, mais les compteurs de SW2 étaient restés à 0. Ce n'était donc pas une preuve du snooping. Le test a été refait depuis VPC2, sur le même switch que le pirate.

Pour finir, les PC retrouvent leur adresse fixe (`ip 192.168.10.101/24` sur VPC1, `ip 192.168.10.102/24` sur VPC2), puis un ping de contrôle vérifie que le trafic légitime passe toujours avec **toutes** les protections actives :

![Ping final](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-07-ping-final.png)

Les réponses reviennent (5/5) : port-security (sticky), BPDU Guard, Root Guard et DHCP Snooping n'empêchent pas le trafic normal.

**Incident avant ce ping final : le sticky avait mémorisé la mauvaise MAC.** Le premier ping de contrôle échouait (`host not reachable`) et le port e1/0 repassait en `err-disabled` à chaque essai. Le message était invisible, car `logging console 3` masque les logs de niveau 4 comme `ERR_DISABLE`. `show running-config interface e1/0` a révélé la cause :

![Sticky sur une MAC parasite](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-07a-sticky-mauvaise-mac.png)

La ligne `switchport port-security mac-address sticky 8afe.749e.ba66` montre que le switch a retenu comme seule adresse autorisée une MAC qui **n'est pas celle de VPC1** (`0050.7966.682c`) : une trame parasite est passée sur le port au moment où le sticky s'est activé. VPC1 était donc traité comme un intrus (Violation Count = 3). Correction en deux temps :
- `switchport port-security violation restrict` : en cas d'intrus, le switch jette ses trames et journalise, mais **ne coupe plus le port** (choix fréquent en entreprise pour ne pas priver un poste de réseau à la moindre alerte) ;
- `no switchport port-security mac-address sticky 8afe.749e.ba66` : on efface l'adresse parasite pour que la MAC de VPC1 soit apprise.

![Table des adresses sécurisées](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp3-switching-avance/captures/tp4-07b-sticky-ok.png)

`show port-security address` affiche désormais **0050.7966.682c** (VPC1) en *SecureSticky* sur Et1/0. L'ancienne entrée `8afe.749e.ba66` apparaît encore dans la table juste après la suppression (affichage non rafraîchi par IOL), mais le ping final ci-dessus prouve que VPC1 est bien accepté. Leçon : après avoir activé le sticky, toujours vérifier **quelle** adresse a été retenue avant de considérer le port comme sécurisé.

### A5.6 Tableau de configuration des protections

| Protection | Équipement / port | Commandes | Action en cas de violation | Vérification |
|---|---|---|---|---|
| Port-security | SW1 e1/0 | `switchport port-security` · `maximum 1` · `mac-address sticky` · `violation shutdown` (test) puis `violation restrict` (final) | Test : port err-disabled · Final : trames de l'intrus jetées + log, port conservé | `show port-security interface e1/0` · `show port-security address` |
| PortFast | SW1 e1/0, SW2 e1/0 | `spanning-tree portfast` | — (port de bordure) | `show spanning-tree` (type `Edge`) |
| BPDU Guard | SW1 e1/0 (test : SW3 e0/1) | `spanning-tree bpduguard enable` | Port err-disabled | log `BLOCK_BPDUGUARD` |
| Root Guard | SW1 e0/1 | `spanning-tree guard root` | Port Root Inconsistent (bloqué, se rétablit seul) | `show spanning-tree inconsistentports` |
| DHCP Snooping | SW2 (VLAN 1), Po1 de confiance | `ip dhcp snooping` · `ip dhcp snooping vlan 1` · `ip dhcp snooping trust` | Réponses DHCP jetées sur les ports non fiables | `show ip dhcp snooping` · `show ip dhcp snooping statistics` |

---

## A6. Journal des événements de blocage


| Heure (horloge du lab) | Switch | Message | Signification |
|---|---|---|---|
| 13:41:47 | SW1 | `%PORT_SECURITY-2-PSECURE_VIOLATION: … MAC address 0050.7966.682c on port Ethernet1/0` | MAC non autorisée sur le port de VPC1 |
| 13:41:49 | SW1 | `%LINK-3-UPDOWN: Interface Ethernet1/0, changed state to down` | Port coupé (err-disabled) |
| 13:45:31 | SW3 | `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Et0/1 with BPDU Guard enabled. Disabling port.` | BPDU reçu sur un port protégé |
| 13:45:31 | SW3 | `%PM-4-ERR_DISABLE: bpduguard error detected on Et0/1, putting Et0/1 in err-disable state` | Port coupé |
| 13:47:59 | SW1 | `%SPANTREE-2-ROOTGUARD_CONFIG_CHANGE: Root guard enabled on port Ethernet0/1.` | Root Guard activé |
| 13:48:28 | SW1 | `%SPANTREE-2-ROOTGUARD_BLOCK: Root guard blocking port Ethernet0/1 on VLAN0001.` | Tentative de prise de root bloquée |
| — (compteur) | SW2 | `show ip dhcp snooping statistics` : **Packets Dropped From untrusted ports = 3** | Offres DHCP du pirate jetées sur e1/1 |

---

# Partie B : Routage (TP5 à TP8)

## B1. Contexte, environnement et topologie


### B1.1 Objectif général

Les quatre TP de la Partie B partent du **même lab**, construit une seule fois au TP5 : une petite entreprise avec trois réseaux locaux, reliés par trois routeurs en ligne, et une sortie vers un « Internet » simulé. Chaque TP ajoute une couche :

- **TP5** : faire communiquer tous les réseaux grâce à des routes écrites à la main ;
- **TP6** : distribuer automatiquement les adresses IP aux PC (DHCP), y compris dans un réseau éloigné du serveur ;
- **TP7** : faire sortir l'entreprise sur Internet avec une seule adresse publique (PAT), et publier un serveur interne (NAT statique) ;
- **TP8** : contrôler qui a le droit de joindre qui (ACL).

Sigles utilisés dans ce rapport : **LAN** (*Local Area Network*, réseau local d'un site), **ISP** (*Internet Service Provider*, fournisseur d'accès Internet), **VPC** (*Virtual PC*, PC virtuel de PNETLab), **SRV** (le serveur de l'entreprise).

### B1.2 Environnement et écarts avec l'énoncé

| Élément | Énoncé | Réalisé | Pourquoi |
|---|---|---|---|
| Plateforme | PNETLab | **PNETLab**, VM OVA du formateur | Outil imposé par l'énoncé |
| Routeurs | Cisco **c7200** | **Cisco IOL L3** (`L3-ADVENTERPRISEK9-M-15.4-2T`), puis IOL 15.7 pour R3 | Aucune image c7200 n'est présente dans ce PNETLab. IOL L3 est un vrai routeur Cisco IOS : les commandes sont **identiques** (`ip route`, `ip dhcp pool`, `ip nat`, `access-list`). R3 a dû passer en 15.7 (voir § B6) |
| PC | non précisés | **VPCS** | Suffisants pour `ping`, `trace` et `ip dhcp` |
| Serveur interne | non précisé | Nœud **IOL L3** nommé **SRV** | Un VPC ne sait que pinger. Un routeur IOS offre un vrai service (Telnet) à publier au TP7 et à filtrer au TP8 |
| « Internet » | réseau externe simulé | Routeur **ISP** avec une interface `loopback0` en **8.8.8.8** | Une *loopback* est une interface virtuelle, toujours active : elle joue « un site sur Internet » à atteindre |

### B1.3 Topologie et plan d'adressage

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

## B2. TP5 : routage statique et routes par défaut


### B2.1 Adresser les routeurs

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

### B2.2 Avant les routes : chaque routeur ne connaît que ses voisins directs

Un routeur connaît automatiquement les réseaux **branchés sur lui** (lignes **C**, *Connected*). Pour tous les autres, il ne sait pas où envoyer. Test depuis VPC1 vers VPC2 :

![Ping avant les routes](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-02-avant-routes.png)

`Destination host unreachable` est renvoyé par **192.168.1.1, c'est-à-dire R1 lui-même** : il ne connaît pas le réseau 192.168.2.0 et jette le paquet.

### B2.3 Les routes statiques et la route par défaut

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

### B2.4 Vérifier la connectivité de bout en bout

Depuis VPC1, on teste un réseau interne de chaque type et l'extérieur :

![Pings OK](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-04-pings-ok.png)

VPC2 (LAN2), SRV (LAN3) et 8.8.8.8 (« Internet ») répondent. Le **ttl** (*Time To Live*) baisse de 1 à chaque routeur traversé : `ttl=62` pour VPC2 (64 au départ, 2 routeurs), `ttl=252` pour SRV et ISP (255 au départ pour un routeur Cisco, 3 routeurs). Le ttl permet donc de compter les sauts.

Le `trace` montre l'**itinéraire** exact :

![Traceroute avant la panne](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp5-05-traceroute-avant.png)

R1 (192.168.1.1) → R2 (10.0.12.2) → R3 (10.0.23.2) → ISP (203.0.113.2). Chaque routeur répond avec l'adresse du port **par lequel le paquet est entré**, d'où 10.0.12.2 pour R2. Le `Destination port unreachable` final n'est pas une erreur : le `trace` de VPCS vise un port fermé exprès, et cette réponse prouve qu'on est arrivé au bout.

### B2.5 Panne d'un lien : pas de reconvergence automatique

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

## B3. TP6 : DHCP sur routeur et relais DHCP


Le **DHCP** (*Dynamic Host Configuration Protocol*) distribue automatiquement à chaque PC son adresse, son masque, sa passerelle et son **DNS** (*Domain Name System*, l'annuaire qui traduit un nom comme « google.com » en adresse IP).

### B3.1 Le serveur DHCP sur R1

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

### B3.2 Le relais DHCP sur R2

Un PC sans adresse envoie sa demande en **broadcast** (un message à tout son réseau). Or **un routeur ne fait jamais passer un broadcast** d'un réseau à l'autre : la demande de VPC2 s'arrêterait à R2, et R1 ne l'entendrait jamais. On configure donc R2 comme **relais** :

```
interface e0/0
 ip helper-address 10.0.12.1
```
- Sur le port côté LAN2, R2 transforme chaque demande DHCP entendue en message **adressé directement** au serveur 10.0.12.1 (R1). C'est la consigne 3.

VPC1 n'a pas besoin de relais : le serveur (R1) est branché sur son propre réseau et entend directement son broadcast.

### B3.3 Les PC obtiennent leur adresse

Sur chaque VPC, `ip dhcp` remplace l'adresse fixe par une adresse reçue automatiquement :

![VPC1 en DHCP](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-01-vpc1-dhcp.png)

VPC1 reçoit **192.168.1.11** avec la passerelle 192.168.1.1. **DORA** résume l'échange DHCP : **D**iscover (le PC cherche un serveur), **O**ffer (le serveur propose une adresse), **R**equest (le PC l'accepte), **A**ck (le serveur confirme). Le double D signifie que le PC a renvoyé sa demande une fois.

![VPC2 en DHCP via le relais](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-02-vpc2-dhcp.png)

VPC2 reçoit **192.168.2.11** d'un serveur situé dans **un autre réseau** : le relais fonctionne.

Pourquoi **.11** et pas .10 ? Avant de donner une adresse, le serveur vérifie par un ping qu'elle est libre. Les PC avaient encore leur ancienne adresse fixe .10 : R1 l'a vue occupée (log `%DHCPD-4-PING_CONFLICT: DHCP address conflict: server pinged 192.168.1.10`) et a pris la suivante. C'est une protection contre les conflits d'adresses. Après un redémarrage du lab, les PC ont bien reçu .10.

### B3.4 Vérifier les baux, la passerelle et le DNS

![Baux sur R1](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-03-baux-r1.png)

`show ip dhcp binding` liste les **baux** (le « contrat de location » d'une adresse, à durée limitée) : 192.168.1.11 et 192.168.2.11, avec l'adresse matérielle (MAC) de chaque PC et l'expiration à 24 h. C'est le livrable « liste des baux attribués ». Aucune adresse entre .1 et .9 n'a été attribuée.

![Paramètres reçus par VPC2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-04-vpc2-show-ip.png)

`show ip` sur VPC2 : adresse et masque `192.168.2.11/24`, passerelle `192.168.2.1`, **DNS `8.8.8.8`**, et **DHCP SERVER `10.0.12.1`** (R1, joint grâce au relais). Les quatre informations exigées par la validation sont bien reçues.

### B3.5 Renouvellement du bail

![Renouvellement](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp6-05-renouvellement.png)

`ip dhcp -r` (*renew*) demande la prolongation du bail : le PC conserve **la même adresse**, parce que le serveur le reconnaît à sa MAC.

---

## B4. TP7 : NAT dynamique (PAT) et NAT statique


Les adresses 192.168.x.x sont **privées** : réservées aux réseaux internes, elles ne sont jamais acheminées sur Internet. Le **NAT** (*Network Address Translation*) permet au routeur de bordure de **remplacer l'adresse privée** d'un paquet par son **adresse publique** avant de l'envoyer vers Internet, puis de faire l'inverse au retour. C'est ce que fait une box à la maison.

### B4.1 Sans NAT, Internet ne sait pas répondre

On retire d'ISP la route temporaire vers 192.168.0.0/16 : ISP se comporte désormais comme le vrai Internet.

![Ping sans NAT](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp7-01-sans-nat.png)

`timeout` : le ping **arrive** chez ISP, mais ISP ne sait pas où renvoyer la réponse vers 192.168.1.11, une adresse qu'il ne connaît pas. À distinguer de `unreachable`, où un routeur répond explicitement qu'il ne connaît pas le chemin. Ici, personne ne répond.

### B4.2 Le PAT sur R3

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

### B4.3 Publier le serveur interne (NAT statique)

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

### B4.4 Plusieurs connexions simultanées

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

## B5. TP8 : listes de contrôle d'accès (ACL)


Une **ACL** (*Access Control List*) est une liste de règles « autorisé / interdit » appliquée sur un port de routeur. Le routeur compare chaque paquet aux lignes **de haut en bas** et applique **la première qui correspond**. Toute ACL se termine par un **refus implicite** (*deny implicite*) invisible : ce qui n'est autorisé par aucune ligne est bloqué.

### B5.1 Connectivité de base, avant l'ACL

![Avant l'ACL](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-01-avant-acl.png)

VPC1 joint le serveur, et le serveur joint VPC1 : sans ACL, tout passe dans les deux sens. C'est la consigne 1.

### B5.2 La politique de sécurité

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

### B5.3 Choix du type et de l'emplacement de l'ACL

- **Type : ACL étendue.** Une ACL **standard** ne regarde que l'**adresse source** : elle ne pourrait que bloquer tout le trafic venant de LAN3, réponses comprises, et VPC1 ne pourrait plus consulter le serveur. Une ACL **étendue** regarde la source, la destination, le protocole et le type de message : elle sait laisser passer une **réponse** tout en refusant une **initiative**.
- **Emplacement : R3, port e0/3, en entrée.** Règle Cisco : une ACL étendue se place **au plus près de la source** du trafic à bloquer. La source, c'est LAN3 : le trafic interdit est jeté dès son entrée dans le routeur, sans traverser le réseau pour rien. Comme l'ACL vise précisément LAN3 → LAN1, elle ne gêne aucun autre flux.

### B5.4 Configuration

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

### B5.5 Tests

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

### B5.6 Effet sur les compteurs et sur le routage

![Compteurs de l'ACL](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/tp4-routage/captures/tp8-06-compteurs-acl.png)

Chaque ligne indique combien de paquets elle a interceptés (`matches`) :
- **Ligne 10 (5 matches)** : les 5 réponses du serveur aux pings de VPC1.
- **Ligne 20 (aucun match)** : aucun échange TCP n'a été testé depuis LAN1. La ligne est prête pour un vrai service (web, Telnet) consulté par les employés.
- **Ligne 30 (5 matches)** : les 5 pings du serveur vers LAN1, refusés.
- **Ligne 40 (5 matches)** : les 5 pings du serveur vers LAN2, autorisés.

Les compteurs prouvent que chaque règle a joué son rôle, et ils servent en exploitation à vérifier qu'une ACL est réellement utilisée.

**Effet sur les protocoles de routage :** ce lab utilise uniquement des routes statiques. Aucun message de routage ne circule entre les routeurs, et l'ACL ne peut donc pas perturber le routage. Avec un protocole dynamique comme OSPF, les routeurs s'échangent des messages *hello* (adresse multicast 224.0.0.5) : une ACL trop large (par exemple un `deny ip any any` sans exception) les bloquerait, le voisinage OSPF tomberait et les routes disparaîtraient. D'où les deux bonnes pratiques appliquées ici : des règles **précises** (source et destination exactes), et un `permit ip any any` final pour ne pas déclencher le refus implicite sur le reste du trafic.

---

# Synthèse

## C1. Problèmes rencontrés

### Partie A : commutation
| Problème | Cause | Solution / leçon |
|---|---|---|
| La VM PNETLab refuse de démarrer (erreur `hv.capable`) après avoir coché « Virtualize Intel VT-x » | Hyper-V est actif sur l'hôte Windows : VMware ne peut pas exposer la virtualisation imbriquée | Case décochée. Les nœuds IOL n'ont pas besoin de VT-x |
| La console « native » de PNETLab n'ouvre rien | Elle dépend d'un programme client absent du PC | Déconnexion, puis reconnexion en choisissant la **console HTML5** (dans le navigateur) |
| SW3 créé en vIOS Switch, différent des autres | Le lab du formateur utilisait des **IOL L2** | SW3 supprimé et recréé en IOL L2 (Ethernet = 4 groupes de 4 ports), pour des sorties et des commandes identiques sur les 3 switchs |
| `config t` refusé : `% Invalid input` | Session revenue en **mode utilisateur** (`SW2>`) après une inactivité | `enable` pour repasser en mode privilégié (`#`). En labo : `line console 0` / `exec-timeout 0 0` pour désactiver la déconnexion automatique (à ne pas faire en production) |
| Commandes coupées par des messages `%CDP-4-DUPLEX_MISMATCH` | Défaut d'IOL sur le duplex annoncé par CDP, sans effet réel | `logging console 3` : seuls les messages de gravité 0 à 3 s'affichent dans la console. `no cdp log mismatch duplex` n'existe pas sur cette image IOL |
| Liens vus `Shr` (partagés) en RSTP | Même défaut de duplex : un lien half-duplex est considéré comme partagé | `spanning-tree link-type point-to-point` |
| RSTP lent (≥ 18 s) au premier essai | Ports des PC non déclarés edge : ils subissent la synchronisation RSTP avec les minuteurs | `spanning-tree portfast` sur les ports des PC |
| Coupure d'un port invisible de l'autre côté (TP1 et TP3) | IOL ne propage pas l'état du lien au voisin | Au TP1, convergence de 6 s (3 hellos manqués) au lieu de moins d'une seconde. Au TP3, couper les **deux** côtés pour simuler un vrai débranchement |
| 2 câbles sur de mauvais ports au TP3 | Étiquettes illisibles lors du câblage dans PNETLab | Détecté avec `show cdp neighbors` ; liste des ports adaptée au lieu de recâbler |
| `Channel group limit reached` au 5ᵉ port | Limite de l'image IOL L2 : 4 ports par EtherChannel | TP3 fait avec 4 liens agrégés, et les 4 câbles restants éteints |
| Fautes de frappe (`spannig-tree`, `mac-adress`, `termnial`…) | Saisie rapide | Le `^` d'`% Invalid input` montre l'endroit exact de l'erreur ; il faut toujours relire l'invite et la réponse du switch |
| Ping final impossible, port e1/0 en `err-disabled` à répétition | Le sticky avait mémorisé une MAC parasite (`8afe.749e.ba66`) au lieu de celle de VPC1 | Diagnostic avec `show running-config interface e1/0` ; MAC parasite supprimée et violation passée en `restrict`. Toujours vérifier `show port-security address` après un sticky |
| `show` ou `interface` refusés | Mauvais mode (`#` au lieu de `(config)#`, ou l'inverse) | Regarder l'invite avant chaque commande ; `do show …` permet d'utiliser `show` depuis le mode config |

### Partie B : routage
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

## C2. Tableau de validation

### Partie A : commutation
| TP | Critère de l'énoncé | Résultat | Preuve |
|---|---|---|---|
| 1 | Le pont racine est celui attendu | ✅ SW1 (priorité 4096) | tp1-03 |
| 1 | Reprise de service après coupure d'un lien | ✅ STP ≈ 48 s, RSTP ≈ 6 s | tp1-06, tp1-08, tp1-09 |
| 2 | Chaque VLAN a un pont racine distinct | ✅ VLAN 10 = SW1, VLAN 20 = SW2 | tp2-01, tp2-02 |
| 2 | Aucun lien redondant inutilisé sans raison | ✅ Les 2 liens de SW3 servent chacun un VLAN | tp2-01, tp2-02 |
| 2 | Reconvergence après panne du root | ✅ SW2 devient root du VLAN 10 (8202) | tp2-03 |
| 3 | Canal actif avec tous ses membres | ✅ Po1(SU), 4/4 membres (P) ; 8 liens impossibles sur IOL | tp3-02, tp3-02a |
| 3 | STP voit un seul lien | ✅ Po1 Root FWD, coût 41 | tp3-03 |
| 3 | La panne d'un membre n'interrompt pas le service | ✅ 15/15 pings avec 3 membres | tp3-04, tp3-05 |
| 4 | Ports non autorisés désactivés ou bloqués | ✅ Port-security, BPDU Guard, Root Guard, DHCP Snooping | tp4-00 à tp4-06 |
| 4 | Le trafic légitime n'est pas affecté | ✅ VPC1 revenu avec la config sticky ; ping final VPC1 → VPC2 OK | tp4-07, tp4-07b |

### Partie B : routage
| TP | Critère de l'énoncé | Résultat | Preuve |
|---|---|---|---|
| 5 | Chaque poste atteint tous les réseaux internes et le réseau externe | ✅ VPC2, SRV et 8.8.8.8 joignables depuis VPC1 | tp5-04, tp5-05 |
| 5 | Expliquer pourquoi le statique ne s'adapte pas à une panne | ✅ R1 garde ses routes vers un lien mort (§ B2.5) | tp5-06, tp5-07, tp5-08 |
| 6 | Les postes obtiennent adresse, masque, passerelle et DNS | ✅ via le serveur local (VPC1) et via le relais (VPC2) | tp6-01, tp6-02, tp6-04 |
| 6 | Les adresses exclues ne sont jamais attribuées | ✅ baux en .11 (puis .10), aucun entre .1 et .9 | tp6-03 |
| 7 | Les postes internes sortent avec l'adresse publique | ✅ Inside global 203.0.113.1 pour VPC1 et VPC2 | tp7-02, tp7-03, tp7-05 |
| 7 | Le serveur interne est joignable depuis l'extérieur | ✅ `telnet 203.0.113.1` depuis ISP → `SRV>` | tp7-04 |
| 8 | Flux autorisés passent, flux refusés bloqués | ✅ 4 tests conformes, compteurs cohérents | tp8-02 à tp8-04, tp8-06 |
| 8 | La politique n'interrompt pas le routage | ✅ Internet et NAT toujours fonctionnels | tp8-05 |

---

## C3. À retenir (fiche de révision)

### Partie A : commutation
- **Élection du root** : le plus petit Bridge ID gagne (priorité + n° de VLAN, puis MAC). On impose le root avec `spanning-tree vlan X priority 4096` (par pas de 4096) et on prévoit un root de secours (8192).
- **Port bloqué** : sur un lien entre deux non-root, à coût égal, c'est le switch au Bridge ID le plus grand qui bloque.
- **802.1D ≈ 50 s** (Max Age 20 + Listening 15 + Learning 15) ; **RSTP < 1 s** sur du vrai matériel, à condition d'avoir des liens **P2p** et des ports PC en **PortFast** (edge).
- **Rapid PVST+** : un arbre par VLAN, ce qui permet de répartir la charge en choisissant un root différent par VLAN.
- **EtherChannel LACP** : `channel-group N mode active` ; le STP ne voit qu'un port `Po` au coût plus bas ; la perte d'un membre ne déclenche aucun recalcul de l'arbre.
- **Toujours vérifier le câblage** avec `show cdp neighbors`.
- **Sécurité L2** :
  - port-security `sticky` + `violation shutdown` sur les ports d'accès ;
  - PortFast + BPDU Guard sur les ports PC ;
  - Root Guard là où le root ne doit pas apparaître ;
  - DHCP Snooping avec `trust` seulement vers le cœur du réseau et les vrais serveurs.
- **Sortir de err-disabled** : `shutdown` puis `no shutdown` (après avoir corrigé la cause). Root Inconsistent se lève tout seul.
- **Lire l'invite** : `>` utilisateur, `#` privilégié, `(config)#` configuration. Sauvegarder avec `write memory` avant tout arrêt d'un équipement.

### Partie B : routage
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

---
