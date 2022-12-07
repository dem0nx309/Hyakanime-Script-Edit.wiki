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

Cela permet d'avoir tous les id et pouvoir détecter si deux id sont les mêmes afin d'éviter de potentiel doublons sur hyakanime. 

/!\ **Dans de rares cas ils ce peut que 2 fiches aient le même id mais qu'ils soit différent merci de toujours vérifier**

# Script info hyak

# Verification Titre