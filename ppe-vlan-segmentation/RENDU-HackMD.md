# PPE Projet 2 : segmentation en VLAN d'un réseau d'entreprise

| | |
|---|---|
| **Étudiant** | Paul Giocanti |
| **Classe** | E1B, Geneva Institute of Technology (GIT) |
| **Cours** | 03 Networking Essentials (CFC 117 / 129) |
| **Projet** | Projet 2, segmentation en VLAN d'un réseau d'entreprise |
| **Date** | 4 décembre 2026 |
| **Dépôt GitHub** | https://github.com/L4ami/tp-reseau-cisco-gns3/tree/main/ppe-vlan-segmentation |

---

## 1. Le besoin et l'idée

Une entreprise veut séparer le trafic de son service comptabilité de celui du reste des employés, pour des raisons de sécurité. Tout le monde est branché sur le même switch (l'appareil qui relie les postes d'un réseau local).

Par défaut, un switch laisse tous ses postes se joindre. La solution est le **VLAN** (*Virtual Local Area Network*, réseau local virtuel) : une cloison montée à l'intérieur du switch. On range chaque port dans un VLAN, et le switch ne fait circuler une trame (un message sur le réseau local) qu'entre les ports du même VLAN.

L'image que je garde : un open space où tout le monde s'entend. Un VLAN donne à la comptabilité sa propre pièce, sans acheter un deuxième switch.

**Ce que la fiche demande :**

1. Configurer 2 VLAN distincts sur le switch.
2. Assigner des ports à chaque VLAN.
3. Tester qu'un poste d'un VLAN ne joint pas un poste de l'autre VLAN.
4. Documenter la configuration VLAN.

---

## 2. Le lab

Le schéma ci-dessous est le réseau que j'ai monté. Il sert de référence pour toute la suite : chaque test cite un poste et une adresse de ce schéma.

![Schéma du lab avec les adresses et les deux VLAN](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/01-topologie.png)

On y lit un switch central (SW1) et quatre postes. Les deux postes du haut forment la comptabilité (VLAN 10), les deux du bas le reste des employés (VLAN 20). Les quatre postes sont dans le même réseau IP, 192.168.1.0/24.

| Poste | Port de SW1 | Adresse IP | VLAN |
|---|---|---|---|
| VPC1 | e0/0 | 192.168.1.11/24 | 10, COMPTA |
| VPC2 | e0/1 | 192.168.1.12/24 | 10, COMPTA |
| VPC3 | e0/2 | 192.168.1.13/24 | 20, EMPLOYES |
| VPC4 | e0/3 | 192.168.1.14/24 | 20, EMPLOYES |

**Outils utilisés :**

- **PNETLab** : le simulateur de réseau utilisé en cours, installé sur mon PC dans une machine virtuelle.
- **Cisco IOL**, image `L2-ADVENTERPRISEK9-M-15.2-IRON-20151103` : un switch Cisco virtuel. La fiche renvoie à la documentation VLAN de Cisco, et ce sont les mêmes commandes que sur un vrai switch Cisco.
- **VPCS** : des postes virtuels très légers, qui savent recevoir une adresse IP et envoyer des pings (un ping est un test « es-tu là ? » envoyé à une adresse).

---

## 3. La méthode de preuve

Prouver qu'un poste ne joint pas un autre ne suffit pas : il faut prouver que c'est bien le VLAN qui bloque. J'ai donc appliqué deux règles.

**Règle 1 : un avant et un après.** Je montre d'abord que les quatre postes se joignent, puis je crée les VLAN, puis je refais exactement les mêmes tests. Sans le « avant », un ping qui échoue pourrait simplement venir d'une panne.

**Règle 2 : ne changer qu'une seule chose.** Les quatre postes ont une adresse du même réseau IP. Si j'avais donné un réseau IP différent à chaque service, les postes n'auraient pas pu se joindre de toute façon, VLAN ou pas, et mon test n'aurait rien prouvé. Ici, entre le « avant » et le « après », ni les adresses ni les câbles ne changent : seul le VLAN change.

Aucune passerelle n'est configurée sur les postes. Une passerelle sert à sortir du réseau par un routeur, et il n'y en a pas dans ce projet.

---

## 4. L'état de départ

### 4.1 Les adresses des postes

Avant tout test, chaque poste doit avoir une adresse. Dans la console de chaque VPCS, j'ai tapé la commande `ip` suivie de l'adresse et du masque, puis `save` pour l'enregistrer.

![Adresse du poste VPC2](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/02-adresse-vpc2.png)

Le poste VPC2 répond `192.168.1.12 255.255.255.0` : l'adresse est prise en compte, et `255.255.255.0` est le masque correspondant à `/24`. La ligne `done` confirme l'enregistrement. Le nom `PC1` affiché à gauche est normal : chaque VPCS est un programme séparé qui se nomme lui-même PC1. Les trois autres postes ont été configurés de la même façon (captures `02-adresse-vpc1`, `02-adresse-vpc3` et `02-adresse-vpc4` dans le dépôt).

| Commande | Ce qu'elle fait |
|---|---|
| `ip 192.168.1.12/24` | Donne au poste l'adresse 192.168.1.12. `/24` indique que les trois premiers nombres désignent le réseau. |
| `save` | Enregistre l'adresse, sinon elle est perdue à l'arrêt du poste. |

### 4.2 Avant les VLAN, tout le monde se joint

C'est la première moitié de la preuve. Depuis VPC1, j'envoie un ping vers chacun des trois autres postes.

![Pings réussis depuis VPC1 avant la création des VLAN](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/03-avant-ping-tous.png)

Les trois pings reçoivent cinq réponses chacun (les lignes `84 bytes from`). VPC1 joint donc VPC2, mais aussi VPC3 et VPC4 : à ce stade, la comptabilité n'est pas isolée du tout.

### 4.3 Pourquoi tout le monde se joint

Pour comprendre ce résultat, je regarde comment le switch range ses ports, avec la commande `show vlan brief`.

![Résultat de show vlan brief avant la configuration](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/04-avant-show-vlan.png)

Les quatre ports `Et0/0` à `Et0/3` sont dans le VLAN 1, nommé `default`. Un switch neuf met tous ses ports dans ce VLAN : tous les postes sont dans la même « pièce », ce qui explique les pings réussis. Les VLAN 1002 à 1005 sont d'anciens VLAN réservés, présents sur tous les switchs Cisco, et ne servent pas ici. On voit aussi en haut de l'écran ma faute de frappe `biref`, expliquée au chapitre 9.

| Commande | Ce qu'elle fait |
|---|---|
| `enable` | Passe en mode administrateur. L'invite passe de `Switch>` à `Switch#`. |
| `show vlan brief` | Affiche la liste des VLAN et les ports rangés dans chacun. |

---

## 5. La configuration des VLAN

C'est le cœur du projet. Je crée les deux VLAN, puis je range les ports dedans. L'écran ci-dessous montre toute la séquence, avec l'état avant en haut et l'état après en bas.

![Création des VLAN, affectation des ports et vérification](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/05-configuration-vlan.png)

En bas de l'écran, le second `show vlan brief` montre le résultat : le VLAN 10 `COMPTA` contient `Et0/0` et `Et0/1`, le VLAN 20 `EMPLOYES` contient `Et0/2` et `Et0/3`, et le VLAN 1 n'a plus aucun port. Les consignes 1 et 2 de la fiche sont remplies.

**Création des VLAN :**

| Commande | Ce qu'elle fait |
|---|---|
| `configure terminal` (abrégé `conf t`) | Entre dans le mode de configuration. L'invite devient `Switch(config)#`. |
| `vlan 10` | Crée le VLAN numéro 10. C'est ce numéro que le switch utilise. |
| `name COMPTA` | Donne au VLAN un nom lisible pour les humains. |
| `vlan 20` puis `name EMPLOYES` | Même chose pour le second VLAN. |
| `exit` | Sort du VLAN et valide sa création. |

**Affectation des ports :**

| Commande | Ce qu'elle fait |
|---|---|
| `interface range ethernet 0/0 - 1` | Sélectionne deux ports d'un coup, `e0/0` et `e0/1`. |
| `switchport mode access` | Déclare le port comme port d'accès : on y branche un poste, et il ne transporte qu'un seul VLAN. |
| `switchport access vlan 10` | Range ces ports dans le VLAN 10. |
| `interface range ethernet 0/2 - 3` puis les deux mêmes lignes avec `vlan 20` | Même chose pour les ports des employés. |
| `end` | Revient au mode administrateur. |

Le VLAN 1 existe toujours, car il ne peut pas être supprimé. Ne plus y laisser de port est une bonne pratique : un appareil branché par erreur sur un port oublié ne se retrouve pas dans le même réseau que les autres.

---

## 6. La preuve d'étanchéité

Je refais maintenant les mêmes pings qu'au chapitre 4, sans avoir touché aux adresses ni aux câbles.

### 6.1 Depuis la comptabilité

![Pings depuis VPC1 après la création des VLAN](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/06-apres-ping-vpc1.png)

Le ping vers VPC2 (192.168.1.12) reçoit toujours cinq réponses : les deux postes de la comptabilité communiquent. Les pings vers VPC3 et VPC4 affichent `not reachable` : la comptabilité ne joint plus les employés.

### 6.2 Depuis les employés

Je vérifie l'autre sens, pour montrer que le blocage n'est pas à sens unique et que le VLAN 20 fonctionne lui aussi à l'intérieur.

![Pings depuis VPC3 après la création des VLAN](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/07-apres-ping-vpc3.png)

VPC3 joint VPC4 (192.168.1.14), qui est dans son VLAN, et ne joint pas VPC1 (192.168.1.11), qui est dans l'autre. La consigne 3 de la fiche est remplie.

### 6.3 Tableau des tests

| # | Depuis | Vers | Même VLAN ? | Avant les VLAN | Après les VLAN |
|---|---|---|---|---|---|
| 1 | VPC1 | VPC2 (192.168.1.12) | Oui | Répond | Répond |
| 2 | VPC1 | VPC3 (192.168.1.13) | Non | Répond | `not reachable` |
| 3 | VPC1 | VPC4 (192.168.1.14) | Non | Répond | `not reachable` |
| 4 | VPC3 | VPC4 (192.168.1.14) | Oui | Non testé | Répond |
| 5 | VPC3 | VPC1 (192.168.1.11) | Non | Non testé | `not reachable` |

### 6.4 Pourquoi « not reachable »

Avant d'envoyer un ping, un poste doit trouver la machine qui possède l'adresse visée. Il pose la question à tout son réseau local : « qui a l'adresse 192.168.1.13 ? ». Cette question s'appelle une requête ARP (*Address Resolution Protocol*).

Le switch ne répète cette question que sur les ports du même VLAN. Quand VPC1 la pose, elle n'arrive donc que chez VPC2. VPC3 ne l'entend jamais et ne répond pas. VPC1 en conclut que personne ne possède cette adresse, d'où `not reachable`.

---

## 7. La sauvegarde de la configuration

Un switch Cisco a deux configurations : celle qui tourne en mémoire (`running-config`), perdue à l'arrêt, et celle qu'il relit au démarrage (`startup-config`). Tant que la première n'est pas copiée dans la seconde, tout le travail disparaît au premier redémarrage.

![Sauvegarde de la configuration du switch](https://raw.githubusercontent.com/L4ami/tp-reseau-cisco-gns3/main/ppe-vlan-segmentation/captures/08-config-sauvegardee.png)

La commande `copy running-config startup-config` se termine par `[OK]` : la configuration est enregistrée. Le haut de l'écran rappelle l'état des VLAN au moment de la sauvegarde.

---

## 8. La configuration documentée

Voici l'ensemble des commandes saisies sur SW1, dans l'ordre. Elles sont aussi dans le fichier `configs/commandes-sw1.txt` du dépôt.

```
enable
configure terminal
vlan 10
 name COMPTA
vlan 20
 name EMPLOYES
exit
interface range ethernet 0/0 - 1
 switchport mode access
 switchport access vlan 10
interface range ethernet 0/2 - 3
 switchport mode access
 switchport access vlan 20
end
copy running-config startup-config
```

| VLAN | Nom | Ports | Postes | Rôle |
|---|---|---|---|---|
| 1 | default | Aucun | Aucun | VLAN d'origine, vidé |
| 10 | COMPTA | e0/0, e0/1 | VPC1, VPC2 | Service comptabilité |
| 20 | EMPLOYES | e0/2, e0/3 | VPC3, VPC4 | Reste des employés |

Pour refaire ou vérifier cette configuration plus tard, la commande à retenir est `show vlan brief` : elle dit en un écran quel port est dans quel VLAN.

---

## 9. Problèmes rencontrés

| Problème | Cause | Solution et leçon |
|---|---|---|
| Au moment d'ajouter le switch, PNETLab proposait le modèle « Cisco vIOS Switch ». | Ce n'est pas le modèle utilisé en cours. Il est plus lourd et ses ports ne portent pas les mêmes noms. | J'ai choisi le modèle « Cisco IOL » avec une image dont le nom commence par `L2`. À retenir : dans cette famille, `L2` désigne un switch et `L3` un routeur. |
| Sur VPC4, la première commande a répondu `host (192.168.1.14) not reachable` (visible sur la capture `02-adresse-vpc4`). | J'ai tapé `ping` au lieu de `ip`. Le poste a cherché à joindre une adresse alors qu'il n'en avait pas encore lui-même. | J'ai retapé la bonne commande, `ip 192.168.1.14/24`. À retenir : `ip` donne une adresse, `ping` teste une adresse. |
| Sur le switch, la commande `show vlan biref` a été refusée avec `% Invalid input detected at '^' marker` (visible sur la capture 04). | Faute de frappe : `biref` au lieu de `brief`. | J'ai retapé la commande. À retenir : le signe `^` pointe exactement le caractère que le switch ne comprend plus. |
| Tous les postes VPCS affichent le nom `PC1`. | Chaque VPCS est un programme indépendant qui se nomme lui-même PC1. | Ce n'est pas une erreur. Le poste se reconnaît à l'onglet de la console et à son adresse. |

---

## 10. Ce que les VLAN apportent en sécurité, et leur limite

**Ce qu'ils apportent à une entreprise :**

- **Limiter les dégâts.** Si un poste est infecté, il ne peut atteindre directement que les machines de son VLAN. L'attaque ne se propage pas de poste en poste dans toute l'entreprise.
- **Empêcher l'écoute.** Les attaques qui consistent à intercepter le trafic des voisins ne fonctionnent qu'à l'intérieur d'un même VLAN.
- **Créer des points de contrôle.** Deux VLAN ne communiquent que si un routeur ou un pare-feu les relie. C'est à cet endroit qu'on écrit les règles et qu'on garde une trace du trafic.
- **Ranger par niveau de confiance.** On sépare couramment les postes, les serveurs, le Wi-Fi des visiteurs et les imprimantes.

**Leur limite :** un VLAN sépare, mais ce n'est pas un pare-feu. Dès qu'un routeur relie deux VLAN sans règle de filtrage, tout le trafic repasse. La sécurité vient de l'ensemble « VLAN + règles entre les VLAN ». Dans ce projet il n'y a pas de routeur, donc l'isolation entre les deux VLAN est totale.

---

## 11. Ce que j'ai appris

- **Un switch neuf met tous ses ports dans le VLAN 1.** C'est pour cela que tout le monde se joint sans configuration.
- **Créer un VLAN et y ranger un port sont deux actions séparées** : `vlan 10` crée, `switchport access vlan 10` range.
- **`show vlan brief` est la commande de contrôle** : avant, pendant et après.
- **Une preuve a besoin d'un avant et d'un après**, et d'un seul changement entre les deux.
- **`not reachable` ne veut pas dire « bloqué par un pare-feu »**, mais « personne n'a répondu à ma question ARP ».
- **Une configuration non sauvegardée n'existe pas** : `copy running-config startup-config` avant d'éteindre.

---

## 12. Pour aller plus loin

Ce projet s'arrête à l'isolation, comme le demande la fiche. Dans une vraie entreprise, deux besoins arrivent ensuite :

- **Autoriser certains échanges entre VLAN**, par exemple laisser la comptabilité imprimer. Il faut alors un routeur qui relie les VLAN (routage inter-VLAN) et des règles qui n'autorisent que le trafic voulu.
- **Étendre les VLAN sur plusieurs switchs.** Le lien entre deux switchs doit transporter plusieurs VLAN à la fois : c'est un lien *trunk*.

---

## 13. Respect des consignes

| # | Consigne de la fiche | Où dans ce rapport | Preuve |
|---|---|---|---|
| 1 | Configurer 2 VLAN distincts sur le switch | Chapitre 5 | Capture 05 : VLAN 10 `COMPTA` et VLAN 20 `EMPLOYES` actifs |
| 2 | Assigner des ports à chaque VLAN | Chapitre 5 | Capture 05 : `Et0/0`, `Et0/1` dans le 10 ; `Et0/2`, `Et0/3` dans le 20 |
| 3 | Tester qu'un poste d'un VLAN ne joint pas un poste de l'autre VLAN | Chapitre 6 | Captures 06 et 07, tableau des tests |
| 4 | Documenter la configuration VLAN | Chapitres 5 et 8 | Tableaux de commandes, configuration complète, fichier `configs/commandes-sw1.txt` |
