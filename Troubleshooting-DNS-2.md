## Observations
Apres avoir démarré tout mes services sans problème visible.
Je ping d'abord le dns de google (`8.8.8.8`et le ping fonctionne, ensuite je ping `www.google.com` et c'est bon puis je tente de pinger `woodytoys.lab ` mais j'ai l'erreur  `Name or service not know`

![image](https://github.com/user-attachments/assets/feb67e13-29de-4f04-b611-57a217e87a91)

## Outils
### Wireshark
Puis je lance une capture wireshark et j'ai une erreur similaire et l'erreur network unreachable montre que le problème se situe probablement au niveau du soa soit entre le résolveur et le soa soit sur le soa lui même.
![Capture d'écran 2024-12-11 152634](https://github.com/user-attachments/assets/ada564f9-6f32-4166-bc40-582040b35b88)

### Logs
Je vais ensuite voir les logs du soa et j'ai des erreurs du type `network unreachable resolving 'www.woodytoys.lab'`
![Capture d'écran 2024-12-11 152748](https://github.com/user-attachments/assets/842e1bd1-9bca-49d7-90c6-11ff935b0ebf)

## Problèmes
Je fais donc la commande `named-checkconf` sur le résolveur et j'ai cette erreur je rajoute donc les forward only dans le fichier de config
![Capture d'écran 2024-12-11 155823](https://github.com/user-attachments/assets/8094fca2-d640-4df0-bb21-1bb5a856be02)

![Capture d'écran 2024-12-11 160034](https://github.com/user-attachments/assets/d5873805-d987-498e-8295-6536686947e5)

Je recheck pour être sur et pareil sur le soa mais plus de problème mais le ping ne passe toujours pas donc il ne reste plus que le fichier de config du soa
![Capture d'écran 2024-12-11 160111](https://github.com/user-attachments/assets/b9fe4002-d906-48d7-8ede-74c874f877f8)

![Capture d'écran 2024-12-11 160205](https://github.com/user-attachments/assets/f964999b-9ede-469c-952a-10aa9f6a666a)

Je fais donc un netsat et je vois que le soa n'est à l'écoute que sur son adresse de loopback ce qui n'est pas bon
![Capture d'écran 2024-12-11 160256](https://github.com/user-attachments/assets/c79af8d3-0a9e-4d15-a397-60d2db1c2fdf)

On peut voir ici que sur le listen-on le soa n'est à l'écoute que de son adresse de loopback
![Capture d'écran 2024-12-11 160352](https://github.com/user-attachments/assets/1828d314-6b7e-40b3-9eb1-41854173b99a)

## Résolution
Je modifie donc la ligne du listen-on en modifiant l'adresse de loopback par any
![Capture d'écran 2024-12-11 160453](https://github.com/user-attachments/assets/4449a0c3-66b9-455f-b348-cd1bbfbd0ece)

on peut voir que après les pings fonctionnent sans problèmes
![Capture d'écran 2024-12-11 160808](https://github.com/user-attachments/assets/26a8e234-190c-4f25-b31a-c779e03a7bd4)
