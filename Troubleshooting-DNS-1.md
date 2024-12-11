## Observations
Apres avoir démarré tout mes services sans problème visible.  
Je ping d'abord le dns de google (`8.8.8.8` et le ping fonctionne, ensuite je ping `www.google.com` mais cela ne marche pas et je reçois l'erreur `Temporary failure in name resolution`

![Capture d'écran 2024-12-11 143844](https://github.com/user-attachments/assets/2258e410-e59e-403e-83c1-34cb0ffdbb15)

## Outils

### Wireshark 
pour essayer de trouver l'erreur je lance donc une capture entre le switch et le dns et je reping `www.google.com` et je vois que mes requêtes son refusées.
![Capture d'écran 2024-12-11 145806](https://github.com/user-attachments/assets/126194b2-03b6-4d3d-9497-8fc9546efc46)

### Logs
Je vais donc ensuite voir les logs du résolveur car j'ai lancer avec `named -g` et je vois cette erreur `allow-query-cache did not match`
![Capture d'écran 2024-12-11 145921](https://github.com/user-attachments/assets/5eec7e84-28dd-40b7-9df2-a81f850e30da)

## Problème
L'erreur provient donc probablement du fichier de config du résolveur, je le check avec `named-checkconf` et il n'y pas de problème, puis j'ouvre le fichier de config et je me rend compte que la plage ip est mal configurée car elle prend les ip 192.168.1.0 alors que le réseau est 192.168.0.0
![Capture d'écran 2024-12-11 150321](https://github.com/user-attachments/assets/e1be8869-7791-4ef7-99ac-8434a28446ab)

## Résolution
je change donc 192.168.1.0 par 192.168.0.0 dans la section allow-recursion du fichier de configuration du resolveur.
![image](https://github.com/user-attachments/assets/9d39cf78-17de-4019-9e14-ffab726130d0)

on peut voir que après les pings fonctionnent sans problèmes
![Capture d'écran 2024-12-11 150716](https://github.com/user-attachments/assets/3a1a8d7c-3be1-46ef-afee-b773b2f25a09)
