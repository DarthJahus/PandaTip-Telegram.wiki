**Ce bot vous permet de recevoir, stocker et envoyer des pandacoins sur Telegram.**

* [💰 Prise en main](#-prise-en-main)
* [💁 Tiper](#-tiper)
* [🌧 Pluie](#🌧-pluie)
* [🌐 Retraits](#-retraits)
* [⁉ Solutions](#-solutions)

## 💰 Prise en main

Créez une adresse de dépôt ou demandez à un ami de vous envoyer quelques pandas.

Utilisez `/deposit` ou `/address` en privé pour obtenir votre adresse sur le bot.

Ceci fait, vous pouvez envoyer des fonds à cette adresse de la même façon que vous le faites avec votre PandaBank.

Utilisez `/balance` en privé pour savoir combien de pandacoins vous possédez dans votre compte.

---

## 💁 Tiper

Une fois que vous possédez quelques pandas, partagez-en avec vos amis.
Utilisez `/tip <user> <amount>`
Assurez-vous d'identifier correctement la personne que vous tipez.

ℹ Vous pouvez tiper plusieurs utilisateurs au même temps, tant que le nombre d'utilisateurs identifiés est le même que le nombre de montants fournis.
>
> Exemple :
>
> `/tip user1 amount1 user2 amount2 user3 amount3 ...`

ℹ Vous pouvez spécifier le montant avant d'identifier l'utilisateur. Dans un tip multiple, vous pouvez trier librement les montants et les identifications.
>
> Exemples :
>
> `/tip amount1 user1`
>
> `/tip amount1 user1 user2 amount2 user3 user4 amount3 amount4 ...`

---

## 🌧 Pluie

🆕 Il est désormais possible de faire pleuvoir sur les membres actifs.
 
Utilisez `/rain <amount> [count]`

Le bot enverra `amount` à chaque membre actif présent dans la file d'attente.

* Le nombre maximal de membres actifs est 30, par défaut (il sera utilisé si `count` n'est pas spécifié);
* Le montant minimal par utilisateur est de 10 PND, par défaut;
* Le nombre minimal de membres pour une pluie est de 5, par défaut.

Si vous spécifiez le nombre de membres à toucher avec la pluie,
le bot fera pleuvoir sur autant d'utilisateurs, ou, si moins d'utilisateurs sont actifs,
sur autant d'utilisateurs actifs qu'il y a.

>
> Examples:
>
> `/rain 200`
>
> `/rain 100 15`

---

## 🌐 Retraits

Besoin de retirer vos pandacoins ?

Utilisez `/withdraw <address> <amount>`

Veuillez bien vérifier votre adresse avant de soumettre votre requête. Cette action ne peut pas être annulée.

ℹ Vous pouvez fournir le montant avant l'adresse.
>
> Exemple :
> `/withdraw amount address`

---

## ⁉ Solutions

### Migration de compte

Si vous avez récemment créé un @username sur Telegram, vous avez sûrement dû remarquer que votre adresse de dépôt a été réinitialisée. Ceci est arrivé parce que votre __ancien__ compte était basé sur votre identifiant unique Telegram.

Ne paniquez pas ! Vous pouvez aisément récupérer vos pandacoins en utilisant la commande `/scavenge` en privé. Tous vos fonds seront transférés à partir du compte basé sur votre identifiant au compte basé sur votre @username.

ℹ Vous devez avoir au minimum 5 pandacoins pour pouvoir récupérer les fonds de votre ancien compte.

### Changement de compte

Vos pandacoins sont liés à votre @username ou, si vous n'en avez pas, à votre identifiant unique Telegram. Soyez conscients que si vous changez votre @username, vous perdez accès aux pandacoins précédemment stockés sur le bot.

Dans ce cas, vous pouvez :

1. Avec votre nouveau @username, demander une nouvelle adresse de dépôt au bot ;
1. Remettre votre ancien @username, et retirer tous vos fonds en spécifiant la nouvelle adresse comme adresse de destination;
1. Remettre votre nouveau @username et vérifier que vos pandacoins ont bien été transférés.

### Perte de @username

Vos pandacoins sont liés à votre @username si vous en possédez un. Dans le cas d'un changement de @username, nous vous conseillons de transférer vos pandacoins vers le nouveau (voir [Changement de compte](#changement-de-compte)). Si un autre utilisateur prend le contrôle de votre nom d'utilisateur (dans le cas où vous le changez et qu'un autre utilisateur l'utilise), cette personne aura aussi accès à vos pandacoins stockés dans PandaTip.

Vous pouvez tenter de contacter un administrateur afin de réclamer la possession du @username. Dans ce cas particulier, les administrateurs vous rendrons vos fonds si et seulement si l'utilisateur chez qui ils sont accepte de les retourner. Vous êtes prévenus.

### Perte de votre compte Telegram

Si vous supprimez votre compte Telegram et aviez un @username, vous pouvez créer un nouveau compte Telegram avec __le même__ @username et regagner accès à vos fonds. Si un autre utilisateur prend possession de votre @username, il aura accès aux fonds qui y sont liés (voir [Perte de @username](#perte-de-@username)).

Si vous supprimez votre compte Telegram et que vous n'aviez pas de @username (ce qui veut dire que vos fonds sont liés à l'identifiant unique de votre ancien compte), vous perdez accès à ce compte sans possibilité de le récupérer (à part si vous pouvez __prouver effectivement__ la possession de cet ancien compte aux administrateurs du bot).

