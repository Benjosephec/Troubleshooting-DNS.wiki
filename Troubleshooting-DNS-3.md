## Observations
Apres avoir démarré tout mes services sans problème visible.
Je ping d'abord le dns de google (`8.8.8.8`et le ping fonctionne, ensuite je ping `www.google.com` et c'est bon puis je tente de pinger `www.woodytoys.lab ` mais j'ai l'erreur  `Name or service not know`

![Capture d'écran 2024-12-11 161717](https://github.com/user-attachments/assets/9089419c-b768-493a-a782-56190c8b446d)

## Outils
### Wireshark
Puis je lance une capture wireshark et j'ai une erreur similaire et l'erreur network unreachable montre que le problème se situe probablement au niveau du soa soit entre le résolveur et le soa soit sur le soa lui même.
![Capture d'écran 2024-12-11 161823](https://github.com/user-attachments/assets/823df566-b6db-415a-8b4b-7f3f50579c6e)

### Dig
Pour vérifier si le problème vient du soa je fait un dig en utilisant le serveur soa directement avec le @ et il marche donc ce n'est pas le soa le problème.
![Capture d'écran 2024-12-11 162031](https://github.com/user-attachments/assets/3af80d9a-df62-45b1-8253-291e9ecae7e3)

## Problèmes
Le problème vient donc du résolveur et surement du forward entre le résolveur et le soa ce que je vais vérifier dans le fichier de configuration.  Et effictivement on se rend compte que les zones ne sont même pas configurées.
![Capture d'écran 2024-12-11 162311](https://github.com/user-attachments/assets/5b314d3b-8e23-4b6e-835a-1721ad050376)

## Résolution
Je configure donc les zones comme suit :
![Capture d'écran 2024-12-11 162522](https://github.com/user-attachments/assets/1157718b-9497-4b3f-b5b3-402c3921f5f5)

on peut voir que après les pings fonctionnent sans problèmes

![Capture d'écran 2024-12-11 162840](https://github.com/user-attachments/assets/4cd6360a-8126-4bca-b53f-4d3e5d914d2f)
