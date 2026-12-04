# 🧱 Isoler la comptabilité d'une PME avec des VLAN

![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-15.2_IOL_L2-1BA0D7?logo=cisco&logoColor=white)
![PNETLab](https://img.shields.io/badge/PNETLab-simulation-0078D4)
![VLAN](https://img.shields.io/badge/VLAN-10_%2B_20-E95420)
![Statut](https://img.shields.io/badge/statut-termin%C3%A9-brightgreen)

> **En une phrase :** j'ai découpé un switch Cisco en deux réseaux séparés, pour que les postes de la comptabilité ne puissent plus être joints par ceux des autres employés, et je l'ai prouvé par des tests avant et après.

Ce dossier est écrit pour être compris **même sans rien connaître** au réseau.<br>
👉 Le rapport complet : [RENDU-HackMD.md](RENDU-HackMD.md)

> Projet réalisé dans le cadre du cours 03 Networking Essentials (CFC 117 / 129), classe E1B, Geneva Institute of Technology (GIT), décembre 2026.

## 📖 Mots à connaître

| Mot | En clair |
|---|---|
| **Switch** | L'appareil qui relie les postes d'un même réseau local, comme une multiprise réseau. |
| **VLAN** | *Virtual Local Area Network* : un réseau séparé créé à l'intérieur du switch. Une cloison invisible. |
| **Port d'accès** | Un port du switch rangé dans un seul VLAN, sur lequel on branche un poste. |
| **Ping** | Un test « es-tu là ? » envoyé à une adresse. |
| **Étanchéité** | Rien ne passe d'un VLAN à l'autre. |

## 🎯 Objectif

Une entreprise veut séparer le trafic de son service comptabilité de celui des autres employés, pour des raisons de sécurité, sans acheter de matériel en plus.

## 🏗️ Architecture

![Schéma du lab](captures/01-topologie.png)

| Poste | Port | Adresse | VLAN |
|---|---|---|---|
| VPC1 | e0/0 | 192.168.1.11/24 | 10 COMPTA |
| VPC2 | e0/1 | 192.168.1.12/24 | 10 COMPTA |
| VPC3 | e0/2 | 192.168.1.13/24 | 20 EMPLOYES |
| VPC4 | e0/3 | 192.168.1.14/24 | 20 EMPLOYES |

Les quatre postes sont volontairement dans le **même réseau IP** : ainsi, seul le VLAN peut expliquer qu'ils ne se joignent plus.

## ✅ Résultats

| Test | Avant les VLAN | Après les VLAN |
|---|---|---|
| VPC1 vers VPC2 (même VLAN) | Répond | Répond |
| VPC1 vers VPC3 (autre VLAN) | Répond | `not reachable` |
| VPC1 vers VPC4 (autre VLAN) | Répond | `not reachable` |
| VPC3 vers VPC4 (même VLAN) | Non testé | Répond |
| VPC3 vers VPC1 (autre VLAN) | Non testé | `not reachable` |

## 🧪 Démarche

1. Monter le lab dans PNETLab : un switch Cisco IOL et quatre postes VPCS.
2. Donner une adresse à chaque poste et prouver que tout le monde se joint.
3. Constater avec `show vlan brief` que tous les ports sont dans le VLAN 1 par défaut.
4. Créer les VLAN 10 et 20, y ranger les ports.
5. Refaire les mêmes pings et prouver l'étanchéité, dans les deux sens.
6. Sauvegarder la configuration du switch.

## ⚠️ Problèmes rencontrés

Détaillés au chapitre 9 du [rapport](RENDU-HackMD.md) : choix du bon modèle de switch dans PNETLab, et deux fautes de frappe expliquées.

## 📁 Contenu du dossier

```
ppe-vlan-segmentation/
├── README.md                ← cette page
├── RENDU-HackMD.md          ← le rapport complet rendu au formateur
├── enonce.md                ← la fiche du projet
├── configs/
│   └── commandes-sw1.txt    ← toutes les commandes du switch
└── captures/                ← les 11 captures du rapport
```

Ce PPE fait partie du dépôt [`tp-reseau-cisco-gns3`](../README.md), avec les TP du même cours.

## 🧠 À retenir

- Un switch neuf met tous ses ports dans le VLAN 1 : tout le monde se voit.
- `show vlan brief` dit en un écran quel port est dans quel VLAN.
- Un VLAN sépare, mais ce n'est pas un pare-feu : relié par un routeur sans règles, tout repasse.
- `copy running-config startup-config`, sinon la configuration disparaît au redémarrage.

## 📚 Pour aller plus loin

- [Documentation VLAN de Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_55_se/configuration/guide/scg_2960/swvlan.html), la ressource donnée par la fiche.
- Suites logiques : le routage inter-VLAN, puis les liens *trunk* entre plusieurs switchs.

---

**Auteur :** Paul Giocanti ([@L4ami](https://github.com/L4ami)) · Décembre 2026<br>
CFC d'informaticien + Bachelor (double certification) · Geneva Institute of Technology
