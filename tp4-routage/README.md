# 🧭 TP Avancés Routing : routage statique, DHCP, NAT/PAT et ACL

![PNETLab](https://img.shields.io/badge/PNETLab-VM_OVA-6A1B9A?style=for-the-badge)
![Cisco IOL](https://img.shields.io/badge/Cisco-IOL_L3-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routage-Statique-F57C00?style=for-the-badge)
![DHCP](https://img.shields.io/badge/DHCP-Relais_helper--address-2E7D32?style=for-the-badge)
![NAT](https://img.shields.io/badge/NAT-PAT_·_Statique-00838F?style=for-the-badge)
![ACL](https://img.shields.io/badge/Sécurité-ACL_étendue-C62828?style=for-the-badge)
![HackMD](https://img.shields.io/badge/Rendu-HackMD-333333?style=for-the-badge&logo=markdown&logoColor=white)

Partie B (routage) des **TP Avancés Switching et Routing** : quatre TP réalisés sur **PNETLab**, sur un même lab de 3 routeurs Cisco IOL L3 en ligne, un serveur interne et un « Internet » simulé.

| TP | Sujet | Ce qui est démontré |
|---|---|---|
| 5 | Routage statique | Routes statiques et route par défaut, traceroute, panne d'un lien sans reconvergence automatique |
| 6 | DHCP et relais | Serveur DHCP sur R1 avec adresses exclues, relais `ip helper-address` vers un autre réseau, baux et renouvellement |
| 7 | NAT / PAT | Tout le réseau sort avec une seule adresse publique (PAT), serveur interne publié en NAT statique, table avec connexions simultanées |
| 8 | ACL | ACL étendue : LAN1 consulte le serveur, le serveur ne peut pas initier vers LAN1 (logique DMZ), compteurs et routage intact |

📄 Rapport complet : [`RENDU-HackMD.md`](RENDU-HackMD.md) · Énoncé : [`enonce.md`](enonce.md) · Preuves : [`captures/`](captures/)
