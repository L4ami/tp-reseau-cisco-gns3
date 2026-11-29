# Énoncé : TP Avancés Switching et Routing (Partie B, Routage)

> Source : [hackmd.io/@Formateur/SyLbZEmJQl](https://hackmd.io/@Formateur/SyLbZEmJQl), énoncé du formateur.
> Transcription structurée de la Partie B (TP5 à TP8). La page d'origine fait foi.

## Contexte

- Chaque réseau représente une entreprise gérée par un ingénieur réseau.
- Plateforme : PNETLab, routeurs **c7200** pour le routage.

---

## TP 5 : Routage statique et routes par défaut

**Objectif :** comprendre le routage statique, la route par défaut et la vérification de la connectivité de bout en bout.

**Consignes :**
1. Construire une topologie de trois routeurs en ligne, chacun desservant un réseau local.
2. Configurer des routes statiques pour que chaque réseau atteigne tous les autres.
3. Configurer une route par défaut sur le routeur de bordure vers le réseau externe simulé.
4. Vérifier la connectivité et l'itinéraire emprunté avec traceroute.
5. Simuler la panne d'un lien et constater l'absence de reconvergence automatique.

**Livrables :** schéma de la topologie avec les réseaux et les interfaces ; tableau des routes statiques et de la route par défaut ; sorties de traceroute avant et après la panne.

**Validation :** chaque poste atteint tous les réseaux internes et le réseau externe ; l'étudiant explique pourquoi le routage statique ne s'adapte pas à une panne.

---

## TP 6 : DHCP sur routeur et relais DHCP

**Objectif :** mettre en place l'attribution automatique d'adresses IP et comprendre le relais DHCP entre réseaux.

**Consignes :**
1. Configurer un pool DHCP sur un routeur pour le réseau local d'une entreprise.
2. Exclure du pool les adresses réservées à l'infrastructure.
3. Configurer un second réseau local dont les postes reçoivent leur adresse depuis le serveur DHCP distant via un relais DHCP.
4. Vérifier les baux attribués et la passerelle transmise aux clients.
5. Tester le renouvellement d'un bail sur un poste client.

**Livrables :** schéma indiquant le serveur DHCP, le relais et les réseaux clients ; plan des plages DHCP et des adresses exclues ; liste des baux attribués (sorties de commandes).

**Validation :** les postes obtiennent une adresse, un masque, une passerelle et un DNS ; les adresses exclues ne sont jamais attribuées.

---

## TP 7 : NAT dynamique et statique (PAT)

**Objectif :** permettre à un réseau privé d'accéder à Internet et publier un service interne.

**Consignes :**
1. Définir les interfaces intérieure et extérieure du routeur de bordure.
2. Configurer une traduction dynamique (PAT) pour que tous les postes internes sortent avec une seule adresse publique.
3. Publier un serveur interne avec une traduction statique.
4. Vérifier les traductions actives et tester l'accès depuis l'extérieur.
5. Analyser la table de traduction après plusieurs connexions simultanées.

**Livrables :** schéma avec les zones intérieure et extérieure et les adresses traduites ; tableau des traductions statiques et dynamiques ; sorties des traductions actives avant et après tests.

**Validation :** les postes internes accèdent à l'extérieur avec l'adresse publique ; le serveur interne est joignable depuis l'extérieur à l'adresse publiée.

---

## TP 8 : Listes de contrôle d'accès (ACL) et routage combinés

**Objectif :** contrôler le trafic entre plusieurs réseaux par des ACL tout en gardant le routage fonctionnel.

**Consignes :**
1. Reprendre la topologie multi-réseaux et vérifier la connectivité de base.
2. Concevoir une politique : un réseau peut consulter le serveur de l'autre, mais l'inverse est bloqué.
3. Appliquer une ACL standard ou étendue à l'endroit le plus pertinent.
4. Tester chaque flux autorisé et refusé.
5. Documenter l'effet de l'ACL sur les compteurs et sur les protocoles de routage.

**Livrables :** schéma de la politique de sécurité entre réseaux ; justification du type d'ACL choisi et de son emplacement ; tableau des tests (flux, résultat attendu, résultat obtenu).

**Validation :** les flux autorisés passent et les flux refusés sont bloqués ; la politique respecte la consigne et n'interrompt pas le routage.
