[README (7).md](https://github.com/user-attachments/files/37064868/README.7.md)
# TP 4 : Des sockets à HTTP — Applications Client-Serveur et Web (ACSW)

**Établissement :** Université Cheikh Anta Diop de Dakar (UCAD) — École Supérieure Polytechnique (ESP)  
**Département :** Génie Informatique (DUT 2 TR / Licence 2 SRT)  
**Année universitaire :** 2026–2027  
**Enseignant :** Dr Keba GUEYE  

**Binôme :**
* Diarietou Oumoul Kalsoum NIANG
* Fatou Ndiollé DIOUF

---

## 1. Objectif du TP

Ce travail pratique a pour objectif d’implémenter des communications client-serveur sur sockets TCP (séquentielles puis concurrentes), de concevoir un protocole applicatif texte (`INV/1.0`) connecté à une base de données MariaDB et d’analyser le fonctionnement du protocole HTTP/1.1 (en-têtes `Content-Length` et `Host`) à travers un serveur Python minimaliste puis le serveur Apache2.

---

## 2. Architecture et adressage IP de la maquette

Les machines virtuelles sont configurées sous **VMware Workstation** sur le réseau privé hôte **`192.168.8.0/24`** (interface `VMnet8`) :

| Machine | Rôle dans le TP | Adresse IP | Services et ports |
| :--- | :--- | :--- | :--- |
| **Hôte Windows** | Poste client | `192.168.8.1` | Clients Python (`client_*.py`), `curl.exe`, navigateur Chrome |
| **VM1 (SERVEUR)** | Serveur de données | `192.168.8.130` | MariaDB (`3306/tcp`, base `netinventaire`), client `nc` |
| **VM2 (CLIENT)** | Serveur applicatif & Web | `192.168.8.131` | Serveurs Python (`5000`, `5001`, `5002`, `8080`), Apache2 (`80`) |

---

## 3. URLs et endpoints Web déployés

### Sites virtuels Apache2 (VirtualHosts par nom — port 80)
* **Site public :** `http://www.smarttech.local/` (`Host: www.smarttech.local` → *Site public de Smarttech Connect*)
* **Site intranet :** `http://intranet.smarttech.local/` (`Host: intranet.smarttech.local` → *Intranet Smarttech : accès réservé au personnel*)

### Routes du serveur HTTP Python (`serveur_http.py` — port 8080)
* **Inventaire complet :** `http://192.168.8.131:8080/` → `200 OK`
* **Filtrage par site :** `http://192.168.8.131:8080/site?nom=Thiès` → `200 OK`
* **Route inexistante :** `http://192.168.8.131:8080/inconnu` → `404 Not Found`
* **Icône navigateur :** `http://192.168.8.131:8080/favicon.ico` → `404 Not Found`
* **Requête non autorisée (`POST`) :** `http://192.168.8.131:8080/` → `405 Method Not Allowed`

---

## 4. Structure des fichiers du dépôt

```text
tp4/
├── netinventaire.sql           # Script SQL de création de la base et de l'utilisateur netinv_app
├── serveur_echo.py             # Partie 2 : serveur d'écho TCP séquentiel (port 5000)
├── client_echo.py              # Partie 2 : client TCP interactif
├── serveur_echo_threads.py     # Partie 3 : serveur d'écho TCP multi-threads (port 5000)
├── serveur_naif.py             # Partie 4.1 : serveur sans délimiteur de messages (port 5001)
├── client_rafale.py            # Partie 4.1 : client envoyant 3 commandes consécutives
├── serveur_inv.py              # Partie 4.2 : serveur applicatif INV/1.0 connecté à MariaDB (port 5002)
├── client_inv.py               # Partie 4.2 : client interactif INV/1.0
├── client_http.py              # Partie 5.1 : client HTTP brut envoyant l'en-tête Host
├── serveur_http.py             # Partie 5.2 : serveur HTTP minimaliste en Python (port 8080)
└── sites/
    └── installer_sites.sh      # Déploiement des VirtualHosts Apache (www.smarttech.local et intranet.smarttech.local)
```

---

## 5. Réponses aux questions (Q1 à Q18)

### Partie 1 : Préparer la maquette

**Q1. Le script crée le compte `'netinv_app'@'192.168.56.12'` et non `'netinv_app'@'%'`. Lancez la même commande de vérification depuis Windows ou VM1 : que se passe-t-il ? Quel principe de sécurité du TP 3 retrouvez-vous ?**
* **Ce qui se passe depuis VM1 (`192.168.8.130`) ou Windows (`192.168.8.1`) :** La connexion est rejetée par MariaDB avec l'erreur `ERROR 1698 (28000): Access denied for user 'netinv_app'@'192.168.8.130'` (ou `@'192.168.8.1'`). Seul l'hôte `192.168.8.131` (VM2) est autorisé à la place du joker `'%'`.
* **Principe de sécurité retrouvé :** Le **principe du moindre privilège** associé au **cloisonnement réseau (restriction d'accès par adresse IP)**, limitant la surface d'attaque en cas de compromission des identifiants.

---

### Partie 2 : Un serveur et un client TCP

**Q2. Associez chacune des cinq étapes numérotées du code à vos observations : quelle ligne fait apparaître l'état `LISTEN` dans `ss` ? Laquelle crée la connexion `ESTAB` ?**
* **Étape 1 (`socket()`) :** création du descripteur de socket TCP IPv4 (`fd=3`) dans le noyau (invisible dans `ss`).
* **Étape 2 (`bind(('0.0.0.0', 5000))`) :** attachement à toutes les interfaces locales sur le port `5000`.
* **Étape 3 (`listen()`) :** fait apparaître l'état **`LISTEN`** dans `ss -tlnp` (`0.0.0.0:5000`).
* **Étape 4 (`accept()`) :** accepte la poignée de main TCP du client et crée la socket de service en état **`ESTAB`** dans `ss -tn` (la socket principale reste en `LISTEN`).
* **Étape 5 (`recv()` / `sendall()`) :** échange des données en majuscules jusqu'à la fermeture par le client (`not donnees`).

**Q3. Le client affiche l'adresse et le port locaux de sa socket. Qui a choisi ce port ? Retrouvez la même connexion dans la sortie de `ss` sur VM2 et comparez avec la Q7 du TP 1.**
* **Choix du port local :** Le port local du client (`61322`) est un **port éphémère** choisi automatiquement par le **système d'exploitation du client (Windows)** lors de l'appel à `connect()`.
* **Correspondance dans `ss` sur VM2 :** Ligne `ESTAB` avec le quadruplet `Local Address:Port = 192.168.8.131:5000` et `Peer Address:Port = 192.168.8.1:61322`.
* **Comparaison avec la Q7 du TP 1 :** Le serveur écoute sur un **port fixe bien connu** (`5000`), tandis que chaque connexion cliente reçoit un **port dynamique/éphémère** distinct (`49152–65535`) pour identifier chaque session de façon unique.

**Q4. Que se passe-t-il pour le client `nc` de VM1 tant que le client Windows est connecté ? Expliquez-le à partir des deux boucles `while` du serveur.**
* **Observation :** Le client `nc` de VM1 reste bloqué sans réponse tant que le client Windows n'a pas fermé sa connexion ; dès que Windows quitte, `nc` reçoit immédiatement sa réponse.
* **Explication :** Le serveur étant **séquentiel (mono-thread)**, l'exécution reste bloquée dans la **boucle `while` interne** sur `conn.recv(1024)` pour le client Windows et ne peut pas remonter à la **boucle `while` externe** (`srv.accept()`) pour traiter `nc`.

**Q5. Quel message obtient le client quand le serveur est arrêté ? Rapprochez-le de l'erreur 10061 du TP 1. Remplacez ensuite `HOTE = "0.0.0.0"` par `"127.0.0.1"`, relancez : qui peut encore se connecter ?**
* **Message d'erreur :** `ConnectionRefusedError: [WinError 10061] Aucune connexion n'a pu être établie car l'ordinateur cible l'a expressément refusée`, causée par l'envoi d'un segment **`TCP RST`** par VM2 en réponse au `SYN` sur un port fermé.
* **Avec `HOTE = "127.0.0.1"` :** La socket n'écoute que sur l'interface de bouclage locale (`lo`) : **seuls les processus exécutés localement sur VM2** peuvent encore se connecter.

---

### Partie 3 : Servir plusieurs clients

**Q6. Combien de threads le serveur affiche-t-il avec trois clients ? Que fait le thread principal pendant que les autres dialoguent ?**
* Avec trois clients simultanés, le serveur affiche **3 threads travailleurs** (`Threads actifs : 3`), soit **4 threads au total** avec le thread principal (`MainThread`).
* Pendant que les threads secondaires gèrent les dialogues clients, le **thread principal retourne immédiatement sur `srv.accept()`** dans la boucle `while True` pour accueillir de nouvelles connexions.

**Q7. Apache et MariaDB servent des centaines de clients. Citez une limite du modèle « un thread par client » quand ce nombre devient très grand, et une autre manière de faire vue en cours.**
* **Limite :** Saturation de la mémoire RAM (pile dédiée par thread) et dégradation CPU due au coût élevé des changements de contexte (*context switching*).
* **Autres approches :** Le **pool de threads/processus pré-alloués** (MPM `worker`/`event` d'Apache) ou le **multiplexage d'E/S non bloquantes** (`select`, `poll`, `epoll`).

---

### Partie 4 : TCP transporte des octets, pas des messages

#### 4.1 Le piège

**Q8. Le client a appelé trois fois `sendall()`. Combien d'appels à `recv()` le serveur a-t-il faits, et qu'a-t-il reçu ? Pourquoi TCP a-t-il le droit d'agir ainsi ? Quel problème cela pose-t-il pour un serveur qui doit exécuter des commandes ?**
* `serveur_naif.py` n'a fait **qu'un seul appel à `recv(1024)`** et a reçu les trois commandes collées : `b'LISTESITE DakarQUIT'`.
* **TCP** est un protocole orienté **flux continu d'octets (*byte stream*)** sans frontières de messages (regroupement par le noyau/algorithme de Nagle). Le serveur ne peut donc pas distinguer les trois commandes distinctes.

#### 4.2 Un protocole applicatif : INV

**Q9. Dans `client_inv.py`, comment le client sait-il qu'il a lu toute la réponse ? Que se passerait-il si le serveur annonçait 3 lignes mais n'en envoyait que 2 ?**
* La première ligne `<code_état> <n> <message>
` indique le nombre exact **`n`** de lignes suivantes ; le client lit l'en-tête puis boucle `n` fois sur `readline()`.
* Si le serveur n'envoie que 2 lignes au lieu de 3, le client reste **bloqué indéfiniment (interblocage / *deadlock*)** sur le 3e `readline()`.

**Q10. La commande `SITE Dakar' OR '1'='1` renvoie-t-elle tout l'inventaire comme l'attaque C.3 du TP 3 ? Quelle écriture dans `serveur_inv.py` l'en empêche ?**
* Non, le serveur répond `404 0 Aucun equipement...`.
* L'utilisation d'une **requête SQL paramétrée** avec `%s` et passage de la valeur dans un tuple séparé (`"WHERE site = %s ORDER BY nom", (argument,)`) neutralise l'apostrophe en la traitant comme une simple chaîne littérale.

**Q11. MariaDB arrêté : quel code reçoit le client, et que montre le terminal du serveur ? Quel principe du TP 3 retrouvez-vous ?**
* Le client reçoit **`503 0 Base de donnees indisponible`**, tandis que le terminal serveur intercepte l'exception `OperationalError` sans planter.
* Principe retrouvé : **gestion maîtrisée des erreurs sans divulgation d'informations internes** (*information disclosure*) et continuité de service.

**Q12. Dessinez l'architecture de cette partie : machines, programmes, protocoles et ports entre chaque niveau. Combien de tiers compte-t-elle ? Qui est client de qui ?**

```text
[Hôte Windows : 192.168.8.1] ──(INV/1.0 sur TCP :5002)──> [VM2 CLIENT : 192.168.8.131] ──(MySQL/TCP :3306)──> [VM1 SERVEUR : 192.168.8.130]
       client_inv.py                                            serveur_inv.py                                   MariaDB (mysqld)
```

* **Architecture à 3 tiers (trois-tiers) :** `client_inv.py` (Windows) est **client** de `serveur_inv.py` (VM2, port `5002`), qui est lui-même **client** de MariaDB (VM1, port `3306`).

---

### Partie 5 : HTTP n'est que du texte dans une socket

**Q13. Les trois requêtes de l'étape 2 partent vers la même adresse IP et le même port. Qu'est-ce qui change, et comment Apache choisit-il le site à servir ? Quel site répond quand `Host` ne correspond à aucun `ServerName` ?**
* Seul l'en-tête HTTP **`Host:`** change (`192.168.8.131`, `www.smarttech.local`, `intranet.smarttech.local`). Apache compare `Host:` aux directives **`ServerName`** de ses `<VirtualHost *:80>`. Si aucun ne correspond, il sert le **premier `VirtualHost` chargé par ordre alphabétique** (site par défaut).

**Q14. Dans la commande `printf`, remplacez la fin `

` par `
`. Que se passe-t-il ? Quel rôle joue la ligne vide dans une requête HTTP ?**
* Apache reste bloqué en attente jusqu'au *timeout*. La **ligne vide (`

`)** délimite la fin des en-têtes HTTP avant le corps éventuel de la requête.

**Q15. Le navigateur affiche la page sans Apache. Relevez dans F12 la ligne d'état et les en-têtes de la réponse, et retrouvez la ligne de `serveur_http.py` qui produit chacun. À quoi sert `Content-Length` ?**
* `HTTP/1.1 200 OK` → `f"HTTP/1.1 {code} {texte}\r\n"`
* `Content-Type: text/html; charset=utf-8` → `f"Content-Type: {type_mime}\r\n"`
* `Content-Length: 786` → `f"Content-Length: {len(donnees)}\r\n"`
* `Connection: close` → `"Connection: close\r\n"`
* **`Content-Length`** indique la taille exacte du corps en octets afin que le client sache où s'arrête la réponse sur le flux TCP.

**Q16. Le terminal du serveur montre une requête que vous n'avez pas tapée (`/favicon.ico`). Qui l'a envoyée, pourquoi, et quel code a-t-elle reçu ? Quel code a reçu la requête `POST` ?**
* `/favicon.ico` est envoyée automatiquement par **Chrome** pour l'icône de l'onglet et reçoit **`404 Not Found`**.
* La requête `POST` reçoit **`405 Method Not Allowed`**.

**Q17. Citez trois choses qu'Apache fait et que `serveur_http.py` ne fait pas.**
1. Le **chiffrement HTTPS (TLS/SSL)** avec gestion des certificats numériques.
2. L'**hébergement virtuel multi-sites (`VirtualHosts`)** routé selon l'en-tête `Host:`.
3. La **sécurité, le contrôle d'accès (`.htaccess`, `Require`) et la journalisation avancée (`access.log`, `error.log`)**, ainsi que la gestion multi-processus/threads des connexions simultanées.

---

## 6. Synthèse et compte rendu

### Tableau comparatif

| Critère | `serveur_echo.py` | `serveur_inv.py` | `serveur_http.py` | `Apache` |
| :--- | :--- | :--- | :--- | :--- |
| **Protocole applicatif** | Aucun (écho brut en majuscules) | `INV/1.0` (protocole texte sur mesure) | `HTTP/1.1` (minimaliste) | `HTTP/1.1` (complet, VirtualHosts, HTTPS) |
| **Délimitation des messages** | Aucune (lecture brute par `recv(1024)`) | Fin de ligne `\n` + compteur `n` de lignes dans l'en-tête | Ligne vide `\r\n\r\n` (en-têtes) + `Content-Length` (corps) | Ligne vide `\r\n\r\n` (en-têtes) + `Content-Length` / `chunked` |
| **Plusieurs clients simultanés** | Non (séquentiel, un seul client à la fois) | Oui (modèle multi-threads : un thread par client) | Non (séquentiel, un seul client à la fois) | Oui (multi-processus / multi-threads MPM) |
| **Accès à la base** | Non | Oui (client PyMySQL vers MariaDB sur VM1:3306) | Oui (MariaDB sur VM1 via `pymysql`) | Indirect (via PHP / CGI / proxy applicatif) |
| **Port d'écoute** | `5000` (TCP) | `5002` (TCP) | `8080` (TCP) | `80` (HTTP) / `443` (HTTPS) |

### Q18. Définition d'un protocole applicatif et délimitation des messages sur TCP
Un **protocole applicatif** (couche 7 du modèle OSI) est un ensemble de règles syntaxiques et sémantiques qui définissent le format des requêtes et des réponses échangées entre deux programmes sur le réseau. Comme **TCP** fournit uniquement un **flux continu d'octets (*byte stream*)** sans frontière de message (regroupement ou fragmentation des segments), chaque protocole doit explicitement délimiter ses messages : **INV** utilise un caractère de fin de ligne **`\n`** et annonce le nombre exact **`n`** de lignes dans sa première ligne (`<code_état> <n> <message>\n`) ; **HTTP** sépare l'en-tête du corps par une **ligne vide (`\r\n\r\n`)** et indique la taille exacte du corps via **`Content-Length`** ; enfin, **MariaDB** préfixe chaque paquet applicatif par un **en-tête binaire de 4 octets** indiquant la longueur exacte du message (3 octets) et son numéro de séquence (1 octet).

---

## 7. Conclusion et livrable

Ce travail pratique nous a permis de passer progressivement des sockets TCP brutes à une architecture web trois-tiers complète reliant un client HTTP, un serveur applicatif et une base de données MariaDB, tout en maîtrisant les enjeux de concurrence (threads) et de cadrage des messages sur un flux TCP.

* **Compte rendu PDF avec les 22 captures d'écran annotées :** `Compte_Rendu_TP4_FINAL-v2.pdf`
