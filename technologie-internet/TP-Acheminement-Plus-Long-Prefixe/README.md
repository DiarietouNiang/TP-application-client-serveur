# TP : Acheminement d’un paquet et règle du plus long préfixe

## 1. Présentation

Ce projet consiste à mettre en place une topologie réseau sous **GNS3** afin d'étudier le routage IP, l'acheminement des paquets et la règle du plus long préfixe (*Longest Prefix Match*).

## 2. Objectifs du TP

- Configurer une topologie réseau, les interfaces IP et les routes statiques.
- Distinguer la remise directe de la remise indirecte.
- Analyser les paquets ARP et ICMP avec Wireshark.
- Observer le changement des adresses MAC et la diminution du TTL.
- Comprendre et appliquer la règle du plus long préfixe.
- Configurer et tester une route par défaut.

## 3. Outils utilisés

| Outil | Utilisation |
|---|---|
| GNS3 2.2.54 | Simulation de la topologie réseau |
| Cisco C7200 | Émulation des routeurs |
| VPCS | Simulation des ordinateurs |
| Wireshark | Capture et analyse des paquets réseau |

## 4. Topologie et plan d'adressage

La topologie est composée de :
- 4 routeurs : R1, R2, R3 et R4 ;
- 4 PC virtuels : PC1, PC2, PC3 et PC4 ;
- 1 commutateur Ethernet : Switch1.

### 4.1. Adressage des routeurs

| Équipement | Interface | Adresse IP | Connexion |
|---|---|---|---|
| R1 | Gi0/0 | 10.0.12.1/30 | R2 |
| R1 | Gi1/0 | 10.0.13.1/30 | R3 |
| R1 | Gi2/0 | 10.0.14.1/30 | R4 |
| R1 | Gi3/0 | 192.168.10.1/24 | Switch1 |
| R2 | Gi0/0 | 10.0.12.2/30 | R1 |
| R2 | Gi1/0 | 172.16.8.1/24 | PC3 |
| R3 | Gi0/0 | 10.0.13.2/30 | R1 |
| R3 | Gi1/0 | 172.16.5.1/24 | PC4 |
| R4 | Gi0/0 | 10.0.14.2/30 | R1 |
| R4 | Loopback0 | 8.8.8.8/32 | Interface virtuelle |

### 4.2. Adressage des PC

| PC | Adresse IP | Passerelle par défaut |
|---|---|---|
| PC1 | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | 192.168.10.12/24 | 192.168.10.1 |
| PC3 | 172.16.8.10/24 | 172.16.8.1 |
| PC4 | 172.16.5.10/24 | 172.16.5.1 |

## 5. Routes statiques configurées sur R1

Les routes suivantes ont été configurées sur le routeur central R1 :

```bash
ip route 172.16.0.0 255.255.0.0 10.0.12.2
ip route 172.16.5.0 255.255.255.0 10.0.13.2
ip route 172.16.5.200 255.255.255.255 Null0
ip route 0.0.0.0 0.0.0.0 10.0.14.2
```

### Explication des routes

| Préfixe de destination | Prochain saut / sortie | Rôle |
|---|---|---|
| 172.16.0.0/16 | 10.0.12.2 | Route vers les réseaux 172.16.x.x via R2 |
| 172.16.5.0/24 | 10.0.13.2 | Route spécifique vers le réseau de PC4 via R3 |
| 172.16.5.200/32 | Null0 | Suppression des paquets destinés à cette adresse |
| 0.0.0.0/0 | 10.0.14.2 | Route par défaut via R4 |

**Remarque :** la route par défaut est utilisée uniquement lorsqu'aucune route plus spécifique ne correspond à l'adresse de destination. R2, R3 et R4 possèdent également une route statique de retour vers le réseau 192.168.10.0/24 via R1.

## 6. Résultats des tests de connectivité

Les tests ont été réalisés depuis PC1 à l'aide de la commande `ping`.

| Destination testée | Résultat | Explication |
|---|---|---|
| 192.168.10.1 (R1) | Réussi | Communication avec la passerelle |
| 192.168.10.12 (PC2) | Réussi | Communication directe dans le même réseau |
| 172.16.8.10 (PC3) | Réussi après ajout de la route /16 | Acheminement via R1 et R2 |
| 172.16.5.10 (PC4) | Réussi après ajout de la route /24 | Acheminement via R1 et R3 |
| 172.16.5.200 | Échec | Destination dirigée vers Null0 |
| 8.8.8.8 (Loopback0 de R4) | Réussi | Acheminement par la route par défaut |
| 172.16.200.1 | Échec | Route /16 sélectionnée via R2 ; destination inaccessible |
| 172.17.0.1 | Échec | Route par défaut vers R4 ; destination inconnue de R4 |

## 7. Analyse Wireshark : évolution du TTL

Lors de la communication entre PC1 et PC3, l'Echo Request traverse deux routeurs.

| Segment | Liaison | Valeur du TTL |
|---|---|---:|
| 1 | PC1 → R1 | 64 |
| 2 | R1 → R2 | 63 |
| 3 | R2 → PC3 | 62 |

Le TTL diminue de 1 à chaque passage par un routeur.

Les adresses IP source et destination restent identiques pendant le trajet, tandis que les adresses MAC changent à chaque liaison Ethernet.

## 8. Conclusion

Ce TP a permis d'étudier le fonctionnement de l'acheminement des paquets IP dans un réseau composé de plusieurs routeurs.

Les manipulations ont mis en évidence :
- La remise directe entre deux machines appartenant au même réseau.
- La remise indirecte à travers une passerelle et plusieurs routeurs.
- Le rôle du protocole ARP dans la résolution des adresses MAC.
- La diminution du TTL à chaque passage par un routeur.
- La sélection de route selon la règle du plus long préfixe.
- Le fonctionnement et les limites de la route par défaut.

Ce travail a ainsi permis de mieux comprendre le rôle des tables de routage dans la communication entre différents réseaux.

## 9. Organisation du projet

```text
TP-Acheminement-Paquet/
│
├── README.md
│
├── topology/
│   └── topology.png
│
├── captures/
│   ├── wireshark/
│   └── gns3/
│
└── rapport/
    └── compte-rendu.pdf
```

## 10. Auteures

**Diarietou Oumoul Kalsome NIANG et Fatou Ndiolle DIOUF**

Classe : DUT2-TR  
Établissement : École Supérieure Polytechnique de Dakar (ESP)  
Module : Technologie Internet  
Année universitaire : 2026-2027
