# Fonctionnement du système de réception et d'envoi du mail

# Explications avec Schéma

![image](https://github.com/user-attachments/assets/1e7fa113-53c0-4a62-8b2b-0ff0ecad7464)

_Schéma extrait du cours Mail 3.4 VDS_

## Étapes du Transfert du Mail

### Étape 1 : Envoi du mail
Alice, ayant l'adresse mail **alice@a.net**, souhaite envoyer un message à son ami Bob dont l'adresse est **bob@b.net**. L'envoi du mail utilise le protocole **SMTP** (Simple Mail Transfer Protocol).

### Étape 2 : Résolution du domaine
Le mail d'Alice passe d'abord par le serveur **MX** de **a.net**. Ce serveur effectue une requête au serveur **DNS** pour résoudre le domaine **b.net** de l'adresse de Bob. L'objectif est de trouver l'adresse du serveur correspondant.

### Étape 3 : Envoi du mail au serveur b.net
Une fois l'adresse du serveur **MX** de **b.net** trouvée, le serveur **MX** d'Alice envoie le mail à **b.net** via le protocole **SMTP**.

### Étape 4 : Stockage du mail dans la mailbox
Le serveur **MX** de **b.net** reçoit le mail et le place dans la **mailbox** de Bob, où il est stocké en attendant qu'il soit consulté.

### Étape 5 : Consultation du mail
Bob, pour lire son mail, utilise un **client de messagerie** qui emploie le protocole **IMAP** pour accéder à sa **mailbox** et récupérer le message, qu'il peut alors lire.

---

# Analyse de traces


# Analyse des échanges SMTP
La capture montre les étapes de la communication **SMTP** entre **192.168.1.4** (client) et **217.12.11.66** (serveur SMTP) :
![image](https://github.com/user-attachments/assets/e34a42a8-a656-4526-919f-915c71b3dbdd)
---

### 1. **Handshake TCP**
- **SYN, SYN-ACK et ACK** :
   - La connexion TCP est établie entre le client (192.168.1.4) et le serveur SMTP (217.12.11.66).
   - Visible dans les lignes **1 à 3**.

**Exemple :**
```
192.168.1.4 -> 217.12.11.66 : SYN
217.12.11.66 -> 192.168.1.4 : SYN, ACK
192.168.1.4 -> 217.12.11.66 : ACK
```

---

### 2. **Établissement de la session SMTP**
- **Message de bienvenue (220)** :
   - Le serveur SMTP répond avec un message d'accueil indiquant qu'il est prêt à recevoir des connexions (**ligne 4**).
- **Commande EHLO** :
   - Le client envoie la commande `EHLO` pour initier la session SMTP (**ligne 6**).
- **Réponse 250 OK** :
   - Le serveur confirme avec un message contenant les fonctionnalités disponibles, telles que **AUTH LOGIN**, **PIPELINING**, et **8BITMIME** (**ligne 7**).

**Exemple :**
```
220 smtp06.mail.xxxx.xxxxx.com ESMTP
EHLO Percival
250-smtp06.mail.xxxx.xxxxx.com
250 AUTH LOGIN PLAIN ...
```

---

### 3. **Authentification et préparation à l'envoi de l'e-mail**
1. **Authentification :**
   - Le client utilise la commande `AUTH LOGIN` pour s'authentifier avec un nom d'utilisateur et un mot de passe encodés en Base64.
   - **Lignes 8 à 13** montrent ces échanges.

2. **Identification de l'expéditeur et du destinataire :**
   - **MAIL FROM** : Le client identifie l'expéditeur (à la ligne **16**).
   - **RCPT TO** : Le client définit le destinataire de l'e-mail (à la ligne **18**).

**Exemple :**
```
AUTH LOGIN
334 VXNlcm5hbWU6
User: Z2Fsdmlu
334 UGFzc3dvcmQ6
Pass: VjF2YXk=
MAIL FROM:<xxxxxxx@xxxx.co.uk>
RCPT TO:<xxxxxxx@xxxxxx.com>
```

---

### 4. **Transmission du contenu de l'e-mail**
- **Commande DATA** :
   - Le client envoie la commande `DATA` pour indiquer qu'il va transmettre le contenu de l'e-mail (**ligne 19**).
   - Le serveur répond avec **"354 go ahead"** pour accorder l'autorisation d'envoi (**ligne 21**).
- **Envoi du message** :
   - Le contenu de l'e-mail est envoyé en fragments de **1460 octets**, comme visible dans les lignes **22 à 57**.
   - Les fragments sont transmis jusqu'à ce que le client termine l'envoi avec un `.` sur une ligne seule.

**Exemple :**
```
DATA
354 go ahead
[Contenu de l'e-mail envoyé en fragments]
.
```

- **Confirmation d'envoi (250 OK)** :
   - Le serveur confirme la réception du message en répondant avec **"250 OK"** (non visible dans la capture fournie).

---

### 5. **Fermeture de la session SMTP et de la connexion TCP**
- **Commande QUIT** :
   - Le client envoie la commande `QUIT` pour signaler la fin de la session SMTP (non visible dans la capture).
- **Fermeture TCP** :
   - La connexion TCP est fermée gracieusement avec un échange des flags **FIN** et **ACK**.

---

## Récapitulatif des ports et protocole de transport
| **Protocole** | **Port Source** | **Port Destination** | **Utilisation**       |
|--------------|----------------|----------------------|----------------------|
| **TCP**      | Dynamique      | 25                   | Transmission SMTP    |

Le protocole **TCP**, orienté connexion et fiable, est nécessaire pour **SMTP** afin d'assurer l'intégrité et l'ordre des données transmises durant l'envoi d'e-mails.

---

### Conclusion
Cette trace illustre les étapes complètes d'une communication SMTP : l'établissement de la connexion TCP, l'authentification, la transmission des données et la fermeture de la connexion. Chaque étape est bien structurée pour garantir un envoi fiable des e-mails.

# Analyse des échanges TCP/IMAP

Cette capture montre les échanges entre un client à l'adresse source **131.151.32.21** et un serveur à l'adresse **131.151.37.122**.
![image](https://github.com/user-attachments/assets/174b75d2-41f1-47f0-adc6-0ded43237b7c)
source : https://wiki.wireshark.org/SampleCaptures
## 1. Handshake TCP
Les étapes **SYN, SYN-ACK et ACK** permettent d'établir la connexion TCP entre le client (**131.151.32.21**) et le serveur IMAP (**131.151.37.122**) via le port 143.
- **Visible dans les lignes 1 à 3.**

## 2. Établissement de la session IMAP
- **Message d'accueil du serveur :**  
  Le serveur IMAP répond avec le message :  
  `"OK IMAP4rev1 server ready"`  
  - **Ligne 5**
  
- **Commande CAPABILITY :**  
  Le client demande les fonctionnalités disponibles sur le serveur via la commande **CAPABILITY**.  
  Le serveur répond avec :  
  `"CAPABILITY completed"`  
  - **Visible dans les lignes 6 et 7.**

## 3. Authentification et sélection de la boîte de réception
- **Authentification :**  
  Le client envoie la commande **LOGIN** avec un identifiant et un mot de passe pour s'authentifier.  
  Le serveur confirme l'authentification avec :  
  `"OK LOGIN completed"`  
  - **Visible dans les lignes 8 et 9.**

- **Sélection de la boîte mail :**  
  Le client utilise la commande **SELECT INBOX** pour accéder à sa boîte de réception.  
  Le serveur répond avec les informations relatives aux e-mails présents dans la boîte.  
  - **Ligne 12 et 13.**

## 4. Récupération des e-mails
- **Commande FETCH :**  
  Le client demande à récupérer les e-mails avec la commande **FETCH**.  
  Le serveur répond en envoyant les en-têtes des e-mails, incluant **FROM**, **SUBJECT**, **DATE**, et **BODY**.  
  - **Visible dans les lignes 14 à 24.**
  
- **Réception des messages :**  
  Les expéditeurs et objets des e-mails sont affichés, indiquant les messages récupérés.  
  - **Lignes 24 à 34.**

## 5. Commande NOOP et maintien de la session
Le client envoie la commande **NOOP** pour garder la session active sans exécuter d'autres actions.  
Le serveur répond par :  
`"OK NOOP completed"`  
- **Visible à plusieurs reprises entre les lignes 36 et 50.**

## 6. Fermeture de la session IMAP
- **Commande LOGOUT :**  
  Le client envoie la commande **LOGOUT** pour fermer la session IMAP.  
  Le serveur confirme la fermeture et termine la session.

- **Fermeture de la connexion TCP :**  
  La connexion TCP est fermée via un échange de **FIN** et **ACK**.  
  - **Visible dans les dernières lignes.**

---
