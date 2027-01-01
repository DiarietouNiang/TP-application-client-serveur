# Lab OSPF Multi-Area : DSTI, DGAE, DGO

Déploiement, vérification et analyse d’un réseau OSPF multi-zones simulé sous **GNS3**.

> TP du module Technologie Internet, DUT2-TR, École Supérieure Polytechnique de Dakar (UCAD), année 2026-2027.

## Objectifs

- Interconnecter 6 routeurs répartis sur 4 zones OSPF avec un plan d’adressage VLSM.
- Configurer et vérifier les routeurs de bordure de zone (ABR).
- Valider les adjacences, les LSDB, les routes inter-zones et les coûts.
- Tester la connectivité de bout en bout et analyser les paquets Hello avec Wireshark.

## Topologie

![Topologie OSPF multi-zones](images/topologie.png)

| Routeur | Router ID | Rôle | Zone(s) |
|---|---|---|---|
| R-DSTI | 1.1.1.1 | ABR | 0 et 10 |
| R-DGO | 2.2.2.2 | ABR | 0 et 30 |
| R-DGAE | 3.3.3.3 | ABR | 0 et 20 |
| R-LABO | 4.4.4.4 | Interne | 10 |
| R-RIP | 5.5.5.5 | Interne | 20 |
| R-PART | 6.6.6.6 | Interne | 30 |

## Plan d’adressage

### Bloc 196.1.95.0/24 (VLSM)

| Sous-réseau | Zone | Usage |
|---|---|---|
| 196.1.95.0/25 | 10 | LAN R-DSTI (PC1, PC2) |
| 196.1.95.128/26 | 20 | LAN R-DGAE (PC6, PC7) |
| 196.1.95.192/27 | 30 | LAN R-DGO (PC4, PC5) |
| 196.1.95.224/30 | 0 | R-DSTI ↔ R-DGAE |
| 196.1.95.228/30 | 0 | R-DGAE ↔ R-DGO |
| 196.1.95.232/30 | 0 | R-DSTI ↔ R-DGO |

### Réseaux internes

| Routeur | Liaison vers l’ABR | Autres réseaux |
|---|---|---|
| R-LABO | 10.10.0.0/30 | 10.10.1.0/24 à 10.10.3.0/24 (loopbacks), 10.10.4.0/24 (LAN, PC3) |
| R-RIP | 10.20.0.0/30 | 10.20.1.0/24 à 10.20.3.0/24 (loopbacks) |
| R-PART | 10.30.0.0/30 | 10.30.1.0/24 (loopback) |

## Commandes de vérification

```
show ip ospf neighbor
show ip ospf | include border|Area
show ip ospf interface brief
show ip ospf database
show ip ospf database summary <réseau>
show ip ospf database router <router-id>
show ip ospf database database-summary
show ip ospf border-routers
show ip route <réseau>
```

## Résultats

- **Adjacences** : tous les voisinages sont à l’état `FULL`, sans élection DR/BDR sur les liens série.
- **Isolation des zones** : le LSA de type 1 de R-LABO est absent de la LSDB de R-DGO.
- **LSDB** : un ABR maintient une base par zone (2 pour R-DSTI, 1 pour R-LABO). R-DGO totalise 33 LSA.
- **ECMP** : R-DGO et R-DGAE équilibrent la charge vers le lien dorsal opposé (coût 12952).
- **Connectivité** : les pings inter-zones testés aboutissent sans perte.
- **Wireshark** : Hello toutes les 10 s vers `224.0.0.5`, Dead Interval de 40 s.

### Exemple de calcul de coût

Pour le LAN `196.1.95.0/25` vu depuis R-DGO :

```
coût = coût vers l’ABR R-DSTI (6476) + métrique du LSA de type 3 (10) = 6486
```

## Réponses aux questions du TP

### 1. Quel est le rôle OSPF de chacun des 6 routeurs ?

| Routeur | Rôle | Justification |
|---|---|---|
| R-DSTI | ABR et routeur de dorsale | Interfaces dans les zones 0 et 10 |
| R-DGO | ABR et routeur de dorsale | Interfaces dans les zones 0 et 30 |
| R-DGAE | ABR et routeur de dorsale | Interfaces dans les zones 0 et 20 |
| R-LABO | Routeur interne | Toutes ses interfaces sont en zone 10 |
| R-RIP | Routeur interne | Toutes ses interfaces sont en zone 20 |
| R-PART | Routeur interne | Toutes ses interfaces sont en zone 30 |

Aucun routeur n’est ASBR : aucune redistribution de routes externes n’est configurée.

### 2. Sur R-LABO, pourquoi 196.1.95.0/25 est marqué `O` et 196.1.95.128/26 `O IA` ?

- `196.1.95.0/25` (`O`, coût 6486) est dans la même zone que R-LABO (zone 10) : c’est une route intra-zone, calculée par SPF.
- `196.1.95.128/26` (`O IA`, coût 13952) est dans la zone 20 : c’est une route inter-zone, reçue sous forme de LSA de type 3 via les ABR et réinjectée en zone 10 par R-DSTI.

### 3. Combien de LSDB maintiennent R-DSTI et R-LABO ?

Un routeur maintient une LSDB par zone à laquelle il est rattaché :

- R-DSTI : **2** (zones 0 et 10).
- R-LABO : **1** (zone 10).

### 4. La migration du LAN DSTI de la zone 0 vers la zone 10 coupe-t-elle le trafic ?

Une coupure brève est possible : OSPF retire le réseau du LSA de type 1 de la zone 0, l’annonce dans la zone 10, puis R-DSTI génère un LSA de type 3 vers la zone 0.

Après la reconvergence, le trafic reprend, car R-DSTI reste la passerelle des postes (`196.1.95.1`). Les routeurs extérieurs à la zone 10 apprennent alors `196.1.95.0/25` en inter-zone (`O IA`).

### 5. Que montre la LSDB sur R-DSTI et R-LABO ?

- **R-DSTI** : deux blocs (zones 0 et 10). La zone 0 contient les Router LSA des 3 ABR et les Summary Net LSA, dont ceux des réseaux `10.x.x.x`.
- **R-LABO** : uniquement la zone 10, avec les Router LSA de `1.1.1.1` et `4.4.4.4`. Les préfixes des autres zones apparaissent en LSA de type 3 annoncés par `1.1.1.1`.
- **Détail de 10.20.1.0** : en zone 0, R-DGAE l’annonce avec une métrique de 6477 (6476 + 1). En zone 10, R-DSTI le réannonce avec 6477 + 6476 = **12953**.

### 6. Sur R-DGO, que renvoient les commandes de base de données ?

- `show ip ospf database router 4.4.4.4` ne renvoie aucune entrée : un LSA de type 1 ne franchit jamais un ABR.
- `show ip ospf database database-summary` affiche **33 LSA** :

| Zone | Router LSA | Summary Net LSA | Total |
|---|---|---|---|
| 0 | 3 | 14 | 17 |
| 30 | 2 | 14 | 16 |

### 7. Comment vérifier le coût de la route `O IA` vers 196.1.95.0/25 sur R-DGO ?

1. `show ip ospf border-routers` : le coût vers l’ABR R-DSTI est 6476.
2. `show ip ospf database summary 196.1.95.0` : R-DSTI annonce le réseau avec une métrique de 10.
3. `show ip route 196.1.95.0` : la table confirme `O IA 196.1.95.0/25 [110/6486] via 196.1.95.233, Serial2/0`.

## Auteures

- Diarietou Oumoul Kalsome NIANG
- Fatou Ndiolle Diouf


Encadreur : Dr Keba Gueye
