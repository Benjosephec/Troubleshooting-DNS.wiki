![image](https://github.com/user-attachments/assets/e34a42a8-a656-4526-919f-915c71b3dbdd)
La capture montre les étapes de la communication **SMTP** entre **192.168.1.4** (client) et **217.12.11.66** (serveur SMTP) :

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