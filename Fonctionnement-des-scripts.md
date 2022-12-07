Dans cette page la fonction de chaque script est expliqué , il est aussi spécifier quels sont les données récoltées et ou sont t'elle récupéré.

# Détection id 404

Ce script détecte si l'id MyAnimeList et AniList ne sont pas des liens morts.

Cela permets de vérifier une potentielle erreur d'un éditeur ou le changement d'un id par l'une de ces deux plateforme , ces deux id sont important car ils sont utilisé par hyakanime pour la fonctionnalité d'import Mal/Ani.

Lorsqu'un id est mort celui ci dans la console en dessous vous indiqueras le message **Mal mort 10** ou **anilist mort 10** ils permettent de savoir que l'id anilist ou myanimelist est mort sur la fiche hyakanime qui a comme identifiant 10 (hyakanime.fr/anime/10)

/!\ **Ce script mettras une alerte que l'id est mort si il n'y as pas d'id mal ou anilist dans la fiche anime**

# Genre Hyakanime

Ce script permet de récupérer tous les genres de anilist en fonction des fiches de hyakanime. Ils sont ensuite mis dans un fichier json qui a ce format:

idHyak,idAnilist,Genres

# Scraping id hyak

Ce script permet de récupérer tous les id MyAnimeList et Anilist de hyakanime . Ceux ci sont ensuite mis dans un fichier json qui a ce format:

idHyak,idAnilist,idMyAnimeList

Cela permet de savoir si deux id sont identique afin d'éviter de potentiel doublons sur hyakanime. 

/!\ **Dans de rares cas ils ce peut que 2 fiches aient le même id mais qu'ils soit différent merci de toujours vérifier**

# Script info hyak

Ce script permet d'automatiser une partie de la modification d'une fiche hyakanime , il permet d'avoir la majorité des information et de les renseigné a hyakanime.

Pour le faire fonctionner il faut etre sur la fiche que vous voulez éditer (ex : https://hyakanime.fr/edit/1929 ) puis lancer le , il va vous demander **l'id Anidb** de l'animé que vous devez lui donner puis il va commencer a faire son travail vous aurez juste a attendre la fin puis vérifier que tous soit bon.

/!\ **Il est obligatoire d'avoir les id Anilist / MyAnimeList et Anidb sans quoi le script ne fonctionneras pas**

/!\ **Le script vous assiste sur une partie du travail mais il est obligatoire de vérifier ce qu'il a rentré. De plus certaines informations comme les plateformes de diffusion doivent être vérifier manuellement**

Les données que le script récupère sont : 

MyAnimeList:

- Format (ex: ONA) 
- Saison (ex: hiver 2006) 
- Nombre d'épisodes 
- Statut de diffusion 
- Durée moyenne 

Anilist:

- Titre romaji 
- Titre natif 
- Titre anglais 
- Source 
- Genres

Anidb:

- Date de début
- Date de fin

/!\ **Pendant l'exécution de ce script merci de ne pas toucher a votre souris ou votre clavier pour le bon fonctionnement de celui-ci**

# Verification Titre

Ce script permet d'avoir le titre sur Hyakanime , MyAnimeList et Anilist ils sont ensuite stocker dans un fichier json qui a ce format : 

idHyak,nomHyakFr,nomHyakRomanji,nomMyAnimeList,nomAnilist

Il permet de comparer les titres des différents sites afin de savoir si les id ont été correctement renseigné.