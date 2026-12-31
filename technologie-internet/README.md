README – TP Acheminement d’un paquet et règle du plus long préfixe
Présentation
Ce projet met en place une topologie réseau sous GNS3 pour étudier le routage IP, l’acheminement des paquets et la règle du plus long préfixe (Longest Prefix Match).
Objectifs
•	Configurer une topologie, les interfaces IP et les routes statiques.
•	Distinguer la remise directe de la remise indirecte.
•	Analyser les paquets ARP et ICMP avec Wireshark.
•	Observer le changement des adresses MAC et la diminution du TTL.
•	Appliquer la règle du plus long préfixe et tester une route par défaut.
Outils utilisés
Outil	Utilisation
GNS3 2.2.54	Simulation de la topologie
Cisco c7200	Émulation des routeurs
VPCS	Simulation des ordinateurs
Wireshark	Analyse des paquets
Topologie et adressage
4 routeurs (R1 à R4), 4 PC virtuels (PC1 à PC4) et 1 switch Ethernet.
Équipement	Interface	Adresse IP	Relie à
R1	Gi0/0	10.0.12.1/30	R2
R1	Gi1/0	10.0.13.1/30	R3
R1	Gi2/0	10.0.14.1/30	R4
R1	Gi3/0	192.168.10.1/24	Switch1
R2	Gi0/0	10.0.12.2/30	R1
R2	Gi1/0	172.16.8.1/24	PC3
R3	Gi0/0	10.0.13.2/30	R1
R3	Gi1/0	172.16.5.1/24	PC4
R4	Gi0/0	10.0.14.2/30	R1
R4	Loopback0	8.8.8.8/32	Internet simulé

PC	Adresse IP	Passerelle
PC1	192.168.10.11/24	192.168.10.1
PC2	192.168.10.12/24	192.168.10.1
PC3	172.16.8.10/24	172.16.8.1
PC4	172.16.5.10/24	172.16.5.1
Routes configurées sur R1
ip route 172.16.0.0 255.255.0.0 10.0.12.2
ip route 172.16.5.0 255.255.255.0 10.0.13.2
ip route 172.16.5.200 255.255.255.255 Null0
ip route 0.0.0.0 0.0.0.0 10.0.14.2
La route par défaut n’est utilisée que lorsqu’aucune route plus spécifique ne correspond. R2, R3 et R4 ont chacun une route de retour vers 192.168.10.0/24.
Résultats des tests
Test depuis PC1	Résultat
Passerelle R1	Réussi
PC2	Réussi
PC3	Réussi après ajout de la route /16
PC4	Réussi après ajout de la route /24
172.16.5.200	Échec (route vers Null0)
8.8.8.8	Réussi
172.16.200.1	Échec (détruit par R2)
172.17.0.1	Échec (détruit par R4)
TTL de l’Echo Request de PC1 vers PC3 : 64, puis 63 après R1, puis 62 après R2.
Structure proposée du dépôt
TP-Acheminement-Paquet/
    README.docx
    topology/topology.png
    captures/wireshark/
    captures/gns3/
    rapport/compte-rendu.pdf
Auteures
Diarietou Oumoul Kalsome NIANG et Fatou Ndiolle Diouf – DUT2-TR, ESP Dakar, année universitaire 2026-2027.
