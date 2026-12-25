# Mode d'emploi de Shopp-y

Shopp-y garde vos produits, les magasins qui les vendent et une liste de courses, et vous prévient quand vous êtes près d'un magasin où vous avez quelque chose à acheter. Tout reste sur votre téléphone et dans les emplacements de sauvegarde que vous choisissez.

Autres langues : [English](manual.en.md) · [Deutsch](manual.de.md) · [Italiano](manual.it.md) · [Lëtzebuergesch](manual.lb.md)

## Premiers pas

### Installation et mises à jour

Shopp-y n'est pas sur le Play Store. Installez l'APK de la dernière version depuis la [page des versions](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Android demande une fois d'autoriser l'installation d'applications depuis cette source.

Ensuite, l'application se met à jour elle-même. Elle cherche une nouvelle version à l'ouverture (au plus toutes les 3 heures) et une fois par jour. Une notification apparaît une fois par nouvelle version ; la toucher ouvre **Paramètres > Mises à jour et infos**, où vous la téléchargez et l'installez. Vous pouvez aussi y vérifier vous-même, ou désactiver la recherche.

### Passer de l'ancien Shopp-y au nouveau

Shopp-y a reçu un nouveau nom interne ; pour Android, c'est donc une autre application. Un ancien Shopp-y ne peut pas se mettre à jour vers le nouveau : sa mise à jour se termine par une erreur. À faire une fois sur chaque appareil :

1. Dans l'ancien Shopp-y, faites une sauvegarde (**Paramètres > Sauvegardes > Sauvegarder maintenant**) et vérifiez qu'elle indique « vérifié ✓ ».
2. Installez le nouveau depuis la [page des versions](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Les deux applications sont alors sur le téléphone ; la nouvelle démarre vide.
3. Dans la nouvelle, restaurez cette sauvegarde avec **Un fichier...** et vérifiez que tout est là.
4. Désinstallez l'ancien Shopp-y. D'ici là, les deux envoient des alertes de magasin.
5. Dans la nouvelle, recréez vos destinations de sauvegarde avec leurs mots de passe, et autorisez la position et les notifications.

Si vos sauvegardes vont seulement sur un serveur, copiez d'abord le fichier le plus récent sur le téléphone, ou ajoutez cette destination dans la nouvelle application et restaurez depuis là.

### Premier démarrage

Une courte visite guidée (9 pages) présente l'essentiel : magasins, produits, liste, achat automatique, veille santé, alertes, paramètres et sauvegardes. La page des alertes a deux boutons pour toujours autoriser la localisation et autoriser les notifications. Vous pouvez la revoir à tout moment via **Paramètres > Mises à jour et infos > Revoir la visite guidée**. Ce mode d'emploi s'ouvre via **Paramètres > Mises à jour et infos > Mode d'emploi**.

### Les quatre onglets

| Onglet | À quoi il sert |
| --- | --- |
| Liste | Ce qu'il faut acheter, coché au fur et à mesure |
| Produits | Tout ce que vous achetez, avec photo, unité, catégorie, magasins, code-barres et achat automatique |
| Magasins | Où vous achetez, avec position et zone d'alerte |
| Paramètres | Apparence, comportement de la liste, alertes, catalogue, sauvegardes, mises à jour |

Glissez vers la gauche ou la droite sur un onglet pour passer au suivant ou au précédent.

### Autorisations

| Autorisation | Pourquoi | Sans elle |
| --- | --- | --- |
| Localisation (pendant l'utilisation) | Reconnaître le magasin où vous êtes, distances, « magasins à proximité » | Les listes montrent tous les magasins, sans distances |
| Localisation (en permanence) | Alertes de magasin et effacement en quittant un magasin | Pas d'alertes de magasin |
| Notifications | Alertes de magasin, avis de mise à jour | Pas de notifications |
| Installer des applis inconnues | Installer les mises à jour depuis l'application | Installer les nouvelles versions à la main |

Prendre des photos et scanner des codes-barres ne demande aucune autorisation d'appareil photo : votre appli photo et les services Google Play font le travail et ne renvoient que le résultat.

## Liste de courses

L'onglet Liste ne montre que les produits marqués comme nécessaires, chacun avec la quantité voulue. Ce qui reste à acheter est en haut ; les articles pris passent, estompés, dans une partie en dessous jusqu'à leur effacement.

### Choisir un magasin

Le champ **Magasin** en haut filtre la liste :

- **Tous les magasins** montre tout.
- **Magasins à moins de xx km** montre seulement les articles vendus dans un magasin à la distance réglée dans les Paramètres (1 à 200 km, 10 par défaut). Visible seulement si le téléphone connaît sa position.
- **Un seul magasin** (le plus proche d'abord, avec sa distance) montre seulement ce qu'il vend.

À l'ouverture, la liste choisit le magasin dans la zone duquel vous vous trouvez. Sinon, elle choisit « Magasins à moins de xx km » si votre position est connue, et « Tous les magasins » sinon. Ouverte depuis une alerte de magasin, elle montre ce magasin. Quand vous entrez dans la zone d'un magasin, ou revenez dans l'app en s'y trouvant, la liste passe à ce magasin. Un magasin reste dans la liste déroulante tant qu'il a des articles sur la liste, y compris ceux déjà pris : il ne disparaît donc pas quand vous prenez le dernier. Les produits sans magasin n'apparaissent que sous « Tous les magasins ».

### Cocher

- **Touchez** un article pour le marquer comme pris. S'il en reste plusieurs, Shopp-y demande combien vous en avez pris, avec la case « Garder les restants sur la liste » (cochée par défaut).
- **Touchez un article pris** pour le remettre dans ce qu'il reste à acheter. Shopp-y demande d'abord, pour qu'un toucher par erreur n'annule rien ; si vous en avez pris plusieurs, vous choisissez aussi combien remettre.
- **Un appui long** ouvre le produit.
- Un produit pris dans un magasin est pris partout.
- Chaque ligne montre la photo, le nom avec sa catégorie dessous en gris (absente en « Groupé par catégorie », où le titre la donne déjà), et à droite la quantité avec l'abréviation de l'unité (« 1,5 kg ») dans une case arrondie. Le lien web est sur la page du produit (appui long).

### Scanner pour cocher

Le bouton de scan (en bas à droite) lit un code-barres avec l'appareil photo. Il cherche dans toute la liste, quel que soit le magasin choisi.

| Vous scannez | Ce qui se passe |
| --- | --- |
| Un produit de la liste | Coché, comme en le touchant |
| Un produit déjà pris | Un court message le dit |
| Un produit connu, absent de la liste | Une fenêtre demande combien vous en avez pris et l'ajoute déjà coché. Si vous êtes dans la zone d'un magasin qui ne le vend pas encore, « Aussi vendu chez (magasin) » est proposé (coché) |
| Un code-barres inconnu | Propose de créer un nouveau produit : code-barres rempli, recherché dans Open Food Facts, et le magasin où vous êtes déjà coché |

### Trier et regrouper

Le bouton de tri propose **Catégorie**, **Groupé par catégorie** et **Nom**. Groupé affiche des en-têtes de catégorie repliables avec un nombre ; dans ce mode, le bouton « Tout replier / déplier » apparaît en haut. Le choix de départ se règle dans **Paramètres > Affichage > Tri par défaut** ; un choix fait dans l'onglet vaut jusqu'à la fermeture de l'application. Les vues groupées peuvent démarrer avec toutes les catégories ouvertes ou repliées.

### Effacer les articles pris

Les articles pris sont retirés de la liste (les produits restent dans le catalogue) :

- chaque jour à une heure fixe (Paramètres, 04:00 par défaut),
- quand vous quittez la zone d'un magasin (Paramètres, localisation en permanence requise),
- ou tout de suite avec le bouton d'effacement en haut.

## Produits

L'onglet Produits est votre catalogue : tout ce que vous achetez, sur la liste ou non.

### La liste des produits

- Chaque ligne montre la photo (ou l'icône de catégorie), l'unité (« par paquet », ou « par 300 g » si le produit a une quantité habituelle) et, si l'achat automatique est actif, son rythme (« 1 paquet tous les 15 jours »).
- Le filtre **Magasin** en haut ne montre que les produits vendus dans un magasin, dans les magasins proches (« Magasins à moins de xx km », par défaut) ou dans **Tous les magasins**. Il démarre sur le magasin où vous êtes, comme l'onglet Liste. La recherche parcourt toujours tous les produits.
- Le bouton panier à droite met la **quantité habituelle** du produit sur la liste de courses (1, sauf si vous en choisissez une autre, p. ex. 300 g), et **+ / -** ajoutent ou enlèvent cette quantité. En dessous, le produit quitte la liste. Touchez le nombre pour le saisir. Jusqu'à 9999 ; les unités marquées « Quantités avec décimales » acceptent aussi 1,5 ou 0,25. Pour les unités marquées « Quantités seulement saisies » (p. ex. grammes), le panier ouvre directement la fenêtre de saisie et seul le nombre est affiché, sans + / - ; touchez-le pour le changer.
- Une ligne rouge **Manque : ...** signale les produits sans magasin, unité ou catégorie.
- **Trier** par catégorie (en-têtes repliables avec un nombre, plus « Tout replier / déplier ») ou par nom.
- **Rechercher** (loupe) trouve le nom, le code-barres, la catégorie, l'unité et les noms de magasins, sans tenir compte des majuscules ni des accents. Plusieurs mots affinent : « cactus lait » trouve le lait vendu chez Cactus.

### La page d'un produit

Toucher un produit ouvre sa page en lecture : photo, un compteur « Sur la liste de courses », catégorie, unité, quantité habituelle, le rythme d'achat automatique avec la prochaine date, code-barres, les magasins qui le vendent, la section **Santé** (voir Veille santé), et un bouton **Ouvrir le lien**. Le crayon ouvre la modification. Touchez la photo pour l'afficher en plein écran : pincez pour zoomer, touchez deux fois pour zoomer sur un endroit (et encore deux fois pour revenir), et fermez-la avec le bouton retour rond ou en tirant la photo vers le bas. Glisser vers le bas ferme aussi la page, mais seulement si elle était déjà tout en haut au début du geste ; remonter jusqu'en haut s'arrête simplement là.

### Ajouter et modifier

Le bouton **+** ajoute un produit. Champs :

| Champ | Remarques |
| --- | --- |
| Code-barres (EAN) | Scannez-le ou tapez-le, puis **Rechercher** dans Open Food Facts (et ses bases sœurs pour cosmétiques, nourriture pour animaux et autres produits) |
| Photo | **Prendre une photo** avec l'appareil, ou en choisir une sur le téléphone |
| Nom | Obligatoire |
| Catégorie | Vos propres catégories, chacune avec une icône |
| Unité | Bouteille, paquet, kg ... votre propre liste. Dans Paramètres > Catalogue > Unités, cochez « Quantités avec décimales (p. ex. 1,5) » pour kg ou l ; les autres restent en nombres entiers. L'**Abréviation** d'une unité (3 caractères max., p. ex. kg, pc) s'affiche à côté des quantités sur la liste. Cochez « Quantités seulement saisies » pour les unités où + / - n'ont pas de sens (p. ex. grammes) |
| Quantité habituelle | Ce que le bouton panier met sur la liste et que + / - ajoutent ou enlèvent, p. ex. 300 g de viande. 1 par défaut |
| Achat automatique | Voir ci-dessous |
| Lien web | Pour les produits achetés en ligne |
| Disponible chez | Choisissez un magasin dans la liste (le plus proche d'abord) et touchez **+** ; recommencez pour chaque magasin qui le vend. La corbeille retire un magasin |
| Santé | Sucres, sel, matières grasses, acides gras saturés, boisson, allergènes, traces, additifs. Remplis par la recherche ; à compléter ou corriger à la main (voir Veille santé) |

Pour un nouveau produit, la recherche remplit tout de suite les champs vides, et une fenêtre liste les champs qui contiennent déjà autre chose. Pour un produit existant, la fenêtre liste chaque changement, données de santé comprises, avec l'ancienne et la nouvelle valeur (un champ vide affiche « – »). Les champs modifiés à la main sont décochés au départ, les autres cochés. Annuler garde vos valeurs ; le code-barres, lui, est toujours gardé. Pour les produits avec code-barres, les valeurs modifiées à la main apparaissent dans la couleur d'accent avec une petite marque de stylo qui gribouille (les photos ont un fin cadre), sur la page de modification et la page du produit ; une note « saisi manuellement » en bas explique la marque. Les produits dont Open Food Facts ne connaît pas le code-barres n'ont pas de marques ; leur page indique « Absent d'Open Food Facts » sous le code-barres, et l'actualisation hebdomadaire continue de vérifier. Reprendre une valeur d'Open Food Facts enlève la marque.

Les photos sont réduites à 1024 pixels maximum et enregistrées en JPEG, pour prendre peu de place. Rien n'est enregistré avant de toucher la coche ; revenir en arrière avec des modifications non enregistrées demande s'il faut les abandonner (aussi pour les magasins, les cartes de fidélité et les destinations de sauvegarde). La corbeille supprime le produit et vous ramène à la liste.

### Achat automatique

L'achat automatique met un produit sur la liste selon un rythme, par exemple un capteur tous les 15 jours.

- Réglez **Tous les** (un nombre), la **période** (jours, semaines, mois, années), la **quantité à chaque fois** et la date du **prochain achat**.
- À cette date, le produit va sur la liste. La date suivante est la précédente plus la période, quel que soit le jour où vous l'avez vraiment acheté.
- S'il est encore sur la liste à la date suivante, les quantités s'additionnent.
- Changez la prochaine date pour recaler le rythme, par exemple après avoir remplacé quelque chose plus tôt.

## Magasins

Un magasin a un nom, une adresse, une position sur la carte et une zone autour. La zone sert aux alertes, à reconnaître le magasin où vous êtes et à l'effacement en partant.

### La liste des magasins

- Chaque ligne montre l'adresse et la distance du magasin (à vol d'oiseau). Une épingle barrée signifie que le magasin n'a pas encore de position.
- **Trier** par distance (par défaut), nom ou adresse.
- **Rechercher** trouve le nom et l'adresse.

### Ajouter et modifier un magasin

1. Touchez **+** (ou le crayon sur la page d'un magasin).
2. Utilisez **Trouver un magasin** sur OpenStreetMap : tapez un nom pour chercher autour de vous, ou touchez le bouton de localisation pour les magasins autour de vous. Choisir un résultat remplit nom, adresse et position.
3. Ou remplissez à la main : tapez l'adresse, ou touchez la carte à l'endroit du magasin (elle s'ouvre sur votre position, ou sur la zone de carte par défaut des paramètres), puis faites glisser le point central sur l'entrée.
4. Réglez la zone : faites glisser la poignée du rayon sur la carte ou utilisez le curseur (30 à 2000 m, 150 m par défaut).
5. Écrivez si vous voulez une **Note**, par exemple les horaires ou un numéro de téléphone. Quand ce magasin est choisi dans la Liste, un bouton (i) en haut affiche la note.
6. Choisissez si vous voulez la **Carte de fidélité** du magasin. **Afficher la carte quand je suis ici** s'active tout seul quand vous en choisissez une ; désactivez-le si vous n'en voulez pas (voir Cartes de fidélité).
7. Ajoutez si vous voulez une photo (prise ou choisie) et désactivez les **Notifications** pour les magasins dont vous ne voulez pas d'alertes.
8. Touchez la coche pour enregistrer.

Les cartes montrent votre position par un point bleu, dans un cercle bleu clair aussi grand que la précision de la position. Le bouton en bas à droite déplace la carte sur votre position.

La carte a un bouton plein écran. La corbeille supprime le magasin et vous ramène à la liste ; les produits restent, ils perdent seulement ce magasin.

### La page d'un magasin

Toucher un magasin ouvre sa page : photo, la note, adresse, distance, une carte (touchez-la pour y aller avec n'importe quelle appli de cartes), et si les alertes sont actives, avec la taille de la zone. Touchez la photo pour l'afficher en plein écran : pincez pour zoomer, touchez deux fois pour zoomer sur un endroit (et encore deux fois pour revenir), et fermez-la avec le bouton retour rond ou en tirant la photo vers le bas. Glisser vers le bas ferme aussi la page, mais seulement si elle était déjà tout en haut au début du geste ; remonter jusqu'en haut s'arrête simplement là.

Si le magasin a une carte de fidélité, la page l'affiche avec son code-barres et son numéro (touchez-la pour l'afficher en plein écran), et indique si la carte est affichée dans la zone.

**Produits de ce magasin** ouvre l'onglet Produits filtré sur ce magasin, avec ses boutons + / -. Utilisez-le à la maison pour remplir la liste avant d'y aller.

## Alertes de magasin

Quand vous entrez dans la zone d'un magasin qui vend quelque chose de votre liste, Shopp-y affiche « x articles à acheter ». Toucher l'alerte ouvre la liste sur ce magasin.

- Les alertes demandent la localisation **en permanence** et les notifications autorisées. **Paramètres > Courses** montre les deux et mène au bon écran d'Android. S'il manque quelque chose, le résumé de **Courses** dans les Paramètres indique « Les alertes de magasin ne fonctionnent pas », et la Liste affiche une ligne : touchez-la pour corriger, ou fermez-la si vous ne voulez pas d'alertes. Il en va de même si la localisation du téléphone est désactivée.
- Chaque magasin a son propre canal de notification : réglez son son et son importance dans Android (**Paramètres > Courses > Alertes de magasin > Son et importance par magasin**).
- Un magasin dont les **Notifications** sont désactivées n'alerte jamais.
- **Alerte seulement dans la zone** (actif par défaut) retire l'alerte quand vous partez, ou quand il n'y a plus rien à acheter là. Désactivé : l'alerte reste jusqu'à ce que vous la balayiez.
- **Remettre l'alerte si elle est balayée** (actif, seulement avec le réglage ci-dessus) et **Remettre la carte de fidélité si elle est balayée** (actif) : les versions récentes d'Android permettent de balayer toute notification. Avec ces réglages, une alerte ou une carte balayée par erreur réapparaît aussitôt tant que vous êtes dans le magasin. L'application vérifie d'abord votre position : si vous êtes déjà parti, l'alerte et la carte disparaissent comme si vous aviez quitté la zone. Quand vous changez la position ou la portée d'un magasin, l'application vérifie aussi où vous êtes : hors de la nouvelle zone, son alerte et sa carte disparaissent ; dedans, elles apparaissent. Dans la zone, toucher l'alerte ouvre la liste et laisse l'alerte en place.
- **Effacer en quittant un magasin** retire les articles pris de ce magasin quand vous sortez.

Les alertes ne sont pas plus précises que la position du téléphone : donnez à un magasin une zone d'au moins 100 à 150 m.

## Cartes de fidélité

Gardez vos cartes de fidélité dans Shopp-y et montrez-les à la caisse sans fouiller votre portefeuille.

### Ajouter une carte

1. Ouvrez **Paramètres > Catalogue > Cartes de fidélité** et touchez **+**.
2. Donnez un nom à la carte (par exemple l'enseigne).
3. Touchez le bouton de scan dans **Numéro de carte** et visez le code-barres de la carte. Le numéro et le type de code-barres sont remplis pour vous. Vous pouvez aussi taper le numéro et choisir le **Type de code-barres** imprimé sur la carte (EAN-13 en cas de doute) ; un aperçu montre le code-barres tel qu'il apparaîtra.
4. Ajoutez si vous voulez une photo de la carte, et choisissez sa **Couleur** (une couleur toute prête ou **Personnalisée…**). Si la photo montre le code-barres, l'application le lit : un numéro de carte vide est rempli, et un numéro différent est proposé avec **Utiliser**.
5. Touchez la coche pour enregistrer.

### Utiliser une carte dans les magasins

Sur la page de modification d'un magasin, choisissez la carte sous **Carte de fidélité**. Plusieurs magasins peuvent partager la même carte : tous les magasins d'une enseigne utilisent une seule carte.

- **Sur la liste :** quand un seul magasin est choisi dans la liste déroulante et qu'il a une carte, un bouton carte apparaît en haut. Il affiche la carte en plein écran, dessinée comme une vraie carte dans sa couleur sur fond noir, toujours en paysage (dans un sens ou dans l'autre). Le code-barres et le numéro sont sur un panneau blanc. Touchez la carte pour la retourner et voir sa photo, si elle en a une. Tirez-la vers le bouton retour rond pour la fermer. L'écran passe à la luminosité maximale et reste allumé, pour que le scanner de la caisse puisse le lire.
- **Afficher la carte quand je suis ici :** une notification avec le code-barres de la carte reste affichée tant que vous êtes dans la zone du magasin et disparaît quand vous partez. Touchez-la pour ouvrir la carte en plein écran. Cela marche même quand les alertes de produits du magasin sont désactivées. Il faut les mêmes autorisations que pour les alertes, et la notification n'apparaît qu'en entrant dans la zone.
- Toutes les notifications de cartes partagent un seul canal, **Cartes de fidélité**, que vous réglez dans Android en un seul endroit.

Supprimer une carte la retire de tous les magasins qui l'utilisaient. Les cartes et leurs photos font partie des sauvegardes.

## Veille santé

La veille santé vous avertit quand un produit contient quelque chose que vous voulez éviter : trop de sucre ou de sel, un allergène ou un additif. Elle s'adresse aux personnes diabétiques, allergiques ou suivant un régime. Tout est désactivé tant que vous ne l'activez pas dans **Paramètres > Veille santé**.

> **Important:** La veille santé est une aide pratique, pas un outil de sécurité. Toutes les données de santé (valeurs nutritionnelles, allergènes, traces et additifs) viennent d'Open Food Facts, une base de données ouverte remplie par des bénévoles. Elles peuvent être manquantes, périmées ou fausses, et chaque avertissement de l'application repose sur elles. L'absence d'avertissement ne signifie jamais qu'un produit est sans danger. Shopp-y n'est pas un avis médical et ne remplace ni l'étiquette, ni votre médecin, ni votre diététicien. L'application est fournie telle quelle, sans aucune garantie, et ses auteurs déclinent toute responsabilité pour les décisions prises avec elle.

Quand vous activez la première option (aussi après avoir tout désactivé), Shopp-y affiche ce texte et vous demande de toucher **J'ai compris**.

### Ce qu'elle peut surveiller

| Quoi | Options |
| --- | --- |
| Sucres, sel, matières grasses, acides gras saturés | Activez-en un, puis choisissez **Avertir si** : En contient, Modéré ou élevé, Élevé (par défaut), ou Plus de tant de grammes pour 100 g |
| Allergènes | Cochez parmi les 14 allergènes que les étiquettes doivent indiquer dans l'UE. **Avertir aussi pour les traces** (activé par défaut) avertit aussi quand un allergène coché figure seulement sous « peut contenir des traces de » |
| Additifs | Cochez les plus courants (colorants, conservateurs, édulcorants ...) ou tapez d'autres numéros E, comme E330. E150 couvre E150a à E150d |

Faible, modéré et élevé suivent les valeurs « feu tricolore » britanniques, qu'Open Food Facts utilise aussi. Pour le sucre : faible jusqu'à 5 g, élevé au-delà de 22,5 g pour 100 g. Les boissons utilisent la moitié de ces seuils, pour 100 ml.

### Quand elle avertit

- Quand vous mettez un produit sur la liste (depuis 0 avec le bouton **+**), et quand vous le cochez ou le scannez au magasin. Une fenêtre liste les avertissements : **Continuer quand même** poursuit, **Annuler** arrête.
- **Avertir quand** choisit où cela se produit : en enregistrant un nouveau produit, en mettant un produit sur la liste, et en le prenant (toucher ou scanner). Les trois sont activés par défaut.
- Les produits avec un avertissement portent un petit signe rouge dans les onglets Liste et Produits.
- La page du produit a une section **Santé** avec ce qui est connu : nutriments avec leur niveau, allergènes, traces et additifs. Ce que vous surveillez apparaît en premier, en rouge.

### D'où viennent les données

Les données santé viennent d'Open Food Facts quand vous recherchez un code-barres. Des bénévoles les saisissent, elles peuvent donc manquer ou être fausses. « Inconnu » veut dire que personne ne les a saisies, pas que le produit est sans risque. Shopp-y n'est pas un avis médical : vérifiez toujours l'étiquette.

Si Open Food Facts ne connaît pas un produit, ouvrez **Santé** en bas de sa page de modification et saisissez vous-même les valeurs ou les allergènes.

### Garder les données à jour

**Actualiser les données des produits** (chaque semaine par défaut, chaque jour, ou désactivé) met à jour depuis Open Food Facts les produits qui ont un code-barres, en Wi-Fi uniquement. Le nom, la photo, le lien et les données santé sont mis à jour, mais jamais un champ que vous avez modifié à la main. **Actualiser maintenant** le fait tout de suite, sur n'importe quelle connexion, et montre où il en est.

Choisissez le **Jour** (pour chaque semaine) et l'**Heure**, dimanche à 02:00 par défaut. Si le téléphone n'est pas en Wi-Fi à ce moment-là, l'actualisation se fait dès qu'il l'est. La date et l'heure de la dernière actualisation sont affichées en dessous. Avec **Synchronisation** sur « Aussi en données mobiles », elle n'attend pas le Wi-Fi (des frais peuvent s'appliquer).

Pour actualiser un produit tout de suite, touchez la loupe à côté de son code-barres sur la page de modification. Chaque changement est listé avec l'ancienne et la nouvelle valeur ; les champs modifiés à la main sont décochés au départ.

Les noms, photos et liens des produits créés avant la veille santé comptent comme modifiés à la main.

Quand rien n'est activé dans la veille santé, les sections Santé des pages produit et de modification sont masquées. Les données santé restent enregistrées et continuent d'être actualisées : tout réapparaît dès que vous activez quelque chose.

## Paramètres

L'onglet Paramètres est un menu court. Chaque entrée montre ce qui est réglé et ouvre sa propre page :

| Page | Réglage | Par défaut |
| --- | --- | --- |
| Affichage | Clair, sombre, noir, ou suivre le système | Suivre le système |
| Affichage | Quand le système est en mode sombre, utiliser : sombre ou noir (seulement avec suivre le système) | Sombre |
| Affichage | Orientation : rotation automatique, portrait, paysage 90°, paysage 270° | Rotation automatique |
| Affichage | Format de date : automatique (selon la langue ; le luxembourgeois utilise JJ/MM/AAAA), JJ/MM/AAAA, JJ.MM.AAAA, AAAA-MM-JJ, MM/JJ/AAAA | Automatique |
| Affichage | Couleurs du fond d'écran (Android 12+) | Désactivé |
| Affichage | Couleur d'accentuation : une couleur toute prête ou **Personnalisée…** (masquée quand les couleurs du fond d'écran sont activées) | Orange |
| Affichage | Anglais, français, allemand, luxembourgeois, italien, ou suivre le système | Suivre le système |
| Affichage | Tri de départ des onglets Liste, Produits et Magasins ; les vues groupées démarrent ouvertes ou repliées | Catégorie, Groupé (ouvert), Distance |
| Veille santé | Ce qui doit déclencher un avertissement, et la fréquence d'actualisation des données (voir Veille santé) | Tout désactivé, actualisation chaque semaine |
| Catalogue | Catégories (nom + icône), Unités et Cartes de fidélité | |
| Courses | Effacer les articles barrés chaque jour, à l'heure choisie (touchez la ligne) | Actif, 04:00 |
| Courses | Effacer en quittant un magasin | Actif |
| Courses | Magasins à proximité : la distance de « Magasins à moins de xx km » | 10 km |
| Courses | Autorisations de localisation et de notification, son et importance par magasin | |
| Courses | Alerte seulement dans la zone | Actif |
| Courses | Remettre l'alerte / la carte de fidélité si balayée | Actif |
| Courses | Zone de carte par défaut : où les cartes s'ouvrent quand votre position est inconnue (déplacez et zoomez, puis Enregistrer) | Non définie (monde entier) |
| Verrouillage de l'app | Demander votre doigt, votre visage ou le code du téléphone, et quand reverrouiller (voir Verrouillage de l'app) | Désactivé |
| Sauvegardes | Destinations, horaire, restauration (voir Sauvegardes) | |
| Mises à jour et infos | Rechercher les mises à jour chaque jour, Vérifier, Installer | Actif |
| Mises à jour et infos | Revoir la visite guidée, Mode d'emploi, À propos de Shopp-y | |

Tous les réglages sont sauvegardés, y compris les destinations de sauvegarde, mais leurs mots de passe seulement si vous chiffrez les sauvegardes.

### Verrouillage de l'app

Avec **Verrouiller l'app**, Shopp-y ne s'ouvre qu'avec votre doigt, votre visage ou le code du téléphone, demandés par Android. Quand vous quittez l'app, elle se reverrouille après le temps choisi, 1 minute au départ. Ce que vous étiez en train de saisir est toujours là après le déverrouillage. La liste des apps récentes n'en montre pas d'image non plus (avant Android 13, les captures d'écran sont alors impossibles aussi). Le téléphone doit avoir son propre verrouillage d'écran. Les alertes de magasin et les notifications de carte de fidélité continuent de fonctionner sans déverrouiller, code-barres de la carte compris. En toucher une ouvre l'app, qui demande d'abord.

## Sauvegardes et restauration

Chaque sauvegarde est un fichier zip nommé `shoppy-AAAAMMJJ-HHMMSS.zip` (`shoppy-auto-AAAAMMJJ-HHMMSS.zip` quand elle est faite après une modification). Il contient un fichier YAML lisible (`shoppy.yaml`) avec tous les produits, magasins, catégories, unités, l'état de la liste, les achats automatiques et les réglages (y compris la langue et le réglage des mises à jour) et vos destinations de sauvegarde, plus un dossier `images/` avec toutes les photos.

### Destinations

Ajoutez-en autant que vous voulez dans **Paramètres > Sauvegardes > Ajouter une destination** ; chaque sauvegarde va vers toutes.

| Type | Ce que vous saisissez |
| --- | --- |
| Dossier sur ce téléphone | Choisir un dossier (téléphone, carte SD, ou dossier synchronisé par une autre appli, p. ex. Syncthing) |
| Nextcloud / WebDAV | Adresse du serveur, nom d'utilisateur, un mot de passe d'application (Nextcloud : Paramètres > Sécurité), chemin facultatif (p. ex. `/backups/Shopp-y`) |
| Partage réseau (SMB) | Nom ou IP du serveur, partage, chemin facultatif (p. ex. `/backups/Shopp-y`), nom d'utilisateur, mot de passe, domaine facultatif |
| Serveur SFTP | Serveur, port (22), chemin facultatif (p. ex. `/backups/Shopp-y`), nom d'utilisateur, mot de passe. L'empreinte du serveur est acceptée la première fois puis vérifiée |

**Tester la connexion** vérifie une destination avant de compter dessus. Les mots de passe sont chiffrés avec le stockage sécurisé du téléphone et ne font partie d'une sauvegarde que si vous la chiffrez (voir ci-dessous). Dans une sauvegarde non chiffrée, qui l'ouvre peut tout de même lire l'adresse du serveur et le nom d'utilisateur d'une destination.

### Chiffrement

Par défaut, toute personne qui obtient un fichier de sauvegarde peut le lire. Activez **Paramètres > Sauvegardes > Chiffrer les sauvegardes** et choisissez un mot de passe (au moins 8 caractères, saisi deux fois) : les nouvelles sauvegardes ne s'ouvrent alors qu'avec lui. Leur nom se termine par `.zip.age`. Les mots de passe de vos destinations y sont alors inclus, et sur un nouveau téléphone celui-ci suffit.

**Notez ce mot de passe en lieu sûr.** Sans lui, personne ne peut ouvrir vos sauvegardes, pas même vous. Si vous le changez, les anciennes sauvegardes gardent le mot de passe avec lequel elles ont été faites. Celles faites avant d'activer le chiffrement restent non chiffrées jusqu'à ce que de plus récentes les remplacent.

Une sauvegarde chiffrée s'ouvre aussi sur un ordinateur, sans Shopp-y, avec l'outil gratuit [age](https://age-encryption.org) : `age -d -o backup.zip shoppy-….zip.age`.

### Quand les sauvegardes ont lieu

- **Sauvegarde quotidienne** à l'heure choisie (03:00 par défaut).
- **Sauvegarder après les modifications** : quelques minutes après un changement (actif par défaut).
- **Sauvegarder maintenant** à tout moment.
- **Sauvegardes quotidiennes à conserver** (10 par défaut) et **Sauvegardes après modifications à conserver** (5 par défaut) : chaque type est compté à part, donc une journée avec beaucoup de changements n'efface jamais vos sauvegardes quotidiennes. Les plus anciennes sont supprimées dans chaque destination. « Sauvegarder maintenant » compte comme une sauvegarde quotidienne.

Quand un serveur est injoignable, l'application réessaie 3 fois en 2 heures environ. Si une sauvegarde automatique échoue toujours, une notification dit où et pourquoi ; touchez-la pour ouvrir les sauvegardes. Le résumé des Paramètres affiche alors « Échec » avec la destination, jusqu'à ce qu'une sauvegarde y réussisse à nouveau.

Dans la liste de restauration, les sauvegardes faites après une modification sont marquées « (après une modification) ».

Chaque sauvegarde est vérifiée comme le ferait une restauration, sans rien changer : tout ce qui est dans l'appli doit être dans la sauvegarde, rien de plus, et chaque produit, magasin, réglage et photo doit être identique. Ensuite, l'appli récupère le fichier dans chaque destination : il doit être exactement le même. Si c'est le cas, la destination affiche « vérifié ✓ » à côté de l'heure (aussi dans le résumé des Paramètres). Sinon, la sauvegarde compte comme échouée et dit ce qui diffère, p. ex. « Vérification échouée : Produits : 2 manquant(s) ».

Le champ **Destination** en haut d'une destination affiche le chemin complet où vont ses sauvegardes. Chaque destination indique quand sa dernière sauvegarde quotidienne et sa dernière sauvegarde après modifications ont réussi, ou pourquoi la dernière a échoué. Dans une destination, vous pouvez cocher quelles sauvegardes automatiques y vont : **Sauvegarde quotidienne** et/ou **Sauvegarder après les modifications** (les deux cochées par défaut), par exemple seulement les sauvegardes de nuit pour un serveur à la maison injoignable la journée. **Sauvegarder maintenant** va là où vont les sauvegardes quotidiennes (vers toutes les destinations actives si aucune n'a Sauvegarde quotidienne cochée).

Pour les destinations réseau (Nextcloud, SMB, SFTP), chaque type coché a un choix **Connexion** : **Données mobiles, même en itinérance**, **Données mobiles, sauf en itinérance** (par défaut) ou **Wi-Fi uniquement**. Par exemple les sauvegardes de nuit même en itinérance, mais celles après modifications seulement sans itinérance. Quand une sauvegarde est due et que la connexion n'est pas autorisée, cette destination attend et sauvegarde toute seule dès qu'elle l'est, avec les données les plus récentes ; seule la plus récente attend. En attendant, la destination affiche « en attente du Wi-Fi » ou similaire. Les dossiers locaux sont sauvegardés tout de suite. **Sauvegarder maintenant** ignore ces choix.

### Restaurer

**Restaurer** liste les sauvegardes trouvées dans une destination, ou permet de choisir **Un fichier...** n'importe où sur le téléphone. Les sauvegardes chiffrées ont un cadenas dans la liste ; pour celles-ci, l'application utilise votre mot de passe actuel ou demande celui avec lequel elles ont été faites. La sauvegarde est d'abord vérifiée ; ensuite elle remplace tous les produits, magasins, catégories, unités, photos et réglages actuels. Les destinations déjà configurées sur l'appareil restent telles quelles ; celles qui manquent sont ajoutées, désactivées. D'une sauvegarde chiffrée, elles reviennent avec leur mot de passe : il suffit de les activer. Sinon, touchez-en une pour saisir son mot de passe ; les dossiers locaux sont toujours à choisir à nouveau. Sur un deuxième appareil, ne les activez que s'il doit aussi y sauvegarder : des appareils qui partagent un dossier suppriment aussi les anciennes sauvegardes les uns des autres. Les autorisations d'Android ne sont pas dans la sauvegarde : si vos magasins utilisent des alertes et qu'il manque quelque chose sur cet appareil, Shopp-y le dit après la restauration et vous mène à la bonne page.

## Astuces

- **Remplir la liste à la maison** depuis la page d'un magasin (**Produits de ce magasin**) ou depuis l'onglet Produits avec les boutons +.
- **Les magasins lointains** (à l'étranger par exemple) restent hors de la vue quotidienne : la liste démarre sur « Magasins à moins de xx km ». Choisissez **Tous les magasins** pour les voir quand même.
- **Nouveau produit en magasin :** scannez-le depuis l'onglet Liste. Shopp-y le crée avec le code-barres, les infos d'Open Food Facts et le magasin où vous êtes.
- **Achat imprévu :** scannez-le depuis l'onglet Liste ; il est ajouté déjà coché, avec l'offre de le lier au magasin où vous êtes.
- **Trouver les produits incomplets** grâce à la ligne rouge **Manque** dans l'onglet Produits, ou en les cherchant.
- **Nouveau téléphone :** installez Shopp-y, restaurez la dernière sauvegarde avec **Un fichier...**, puis réactivez les destinations de sauvegarde (voir la restauration).
- **Après un plantage :** au démarrage suivant, Shopp-y montre ce qui s'est passé. Touchez **Copier** et envoyez les détails, pour que le problème puisse être corrigé. Rien n'est envoyé tout seul.
