ATHLETICA 4.0.0 BÊTA — VERSION DE TEST

Cette archive est une version de prévisualisation à tester avant toute décision de publication définitive.
Elle repart de la version 3.8.3 et conserve la clé de stockage local existante : athletica-v1.
Elle ne supprime pas les activités déjà enregistrées et ne transforme pas le fichier FIT original.

FONCTIONS CONSERVÉES DE LA VERSION 3.8.3
- Import d'activités de course au format FIT uniquement, avec contrôle d'intégrité, contrôle des doublons et conservation du fichier FIT binaire original (dans la limite de taille existante de 256 Ko).
- Archivage des messages FIT décodés, des points de trace et des échantillons cardiaques horodatés.
- Calories, suivi des chaussures, mensurations, planning de course et sauvegarde/restauration JSON.
- Vue d'ensemble avec kilomètres hebdomadaires, temps de course hebdomadaire, nombre de séances de musculation de la semaine, dernière course et durée.
- Objectifs mensuels configurables : séances totales, courses, séances de musculation, distance ou temps de course.
- Bibliothèque de phrases de motivation modifiable par l'utilisateur, avec phrase du jour.
- Fonds d'écran sportifs sélectionnables page par page, avec retour possible au fond classique.
- Page Progression avec filtres 1, 3, 6 et 12 mois, statistiques course et musculation, comparaison des périodes et records.
- Suivi de musculation : programmes, séances, précédentes performances par exercice, progression par exercice, records, historique groupé par exercice, ajout/suppression/réorganisation des séries, repos réglable et minuteur automatique après validation d'une série.

NOUVEAUTÉS 4.0.0 BÊTA — COURSE
1. Nouveau type de course « Échauffement » dans la saisie manuelle, la planification et le filtre d'historique.
2. Nouvelle page « Analyse détaillée » accessible depuis chaque sortie.
3. Décomposition d'une séance à partir d'une description en langage naturel. Exemples pris en charge :
   - 10 min échauffement / 3 × 5 min rapide avec 2 min de récup / 5 min retour au calme.
   - 6 × 400 m avec 1 min 30 de récupération.
   - 3 × 5 min à allure 4:30/km avec 2 min de récupération.
4. Les phases peuvent être par durée ou par distance, et les deux modes peuvent être mélangés dans la même séance.
5. Les récupérations sont générées entre les répétitions (N-1 par défaut) ; l'utilisateur peut ajouter une récupération finale, changer l'ordre, le type, la mesure et l'allure cible avant d'enregistrer.
6. La décomposition validée est sauvegardée avec la sortie : description, phases, répétitions, temps/distance et allure cible. Elle reste visible et modifiable ultérieurement.
7. Les statistiques par phase utilisent les horodatages et distances cumulées du FIT. Sont présentés : temps, distance, allure, FC moyenne/max/min, dénivelé positif/négatif et calories approximatives lorsque la dépense totale est connue.
8. Analyse libre : création de segments par temps (mm:ss) ou distance (km), enregistrement de plusieurs segments et comparaison de leur allure et de leur FC.
9. Les statistiques calculées restent séparées des valeurs résumées du FIT. Les données absentes ne sont pas inventées. Les calories par segment sont explicitement indiquées comme une estimation proportionnelle à la durée.
10. Aucun affichage de cadence n'a été ajouté.

ANALYSE CARDIAQUE
- Les vues de tendance moyenne/max/min et les comparaisons de sorties restent disponibles.
- Les zones cardiaques disposent maintenant de quatre seuils personnalisables en bpm. Le temps en zone est estimé à partir des intervalles entre mesures cardiaques FIT horodatées ; les trous de mesure supérieurs à 30 secondes sont exclus.
- Dérive cardiaque et récupération après l'effort restent des indicateurs conditionnés à la présence d'échantillons adaptés. Ils ne sont pas calculés si les données sont insuffisantes.

MUSCULATION
- Suppression de l'indicateur de volume total en kilogrammes par groupe musculaire, qui n'était pas utile à l'objectif de suivi choisi.
- Les données détaillées historiques restent conservées dans gym et gymSessions. Les séries ne sont pas fusionnées en une seule charge moyenne : chaque charge et répétition réellement saisie est préservée.

DONNÉES ET COMPATIBILITÉ
- Clé localStorage inchangée : athletica-v1.
- Les nouvelles phases et analyses sont stockées comme annotations supplémentaires sur chaque sortie ; elles ne modifient pas fitData, les messages FIT ni le fichier original archivé.
- Les anciennes sorties sans trace FIT restent consultables. Pour celles-ci, l'utilisateur peut enregistrer une structure de séance, mais les statistiques fines par phase/segment seront signalées indisponibles faute de points de trace.
- Le dossier ne modifie pas les données de Safari tant que les fichiers ne sont pas déployés et utilisés dans le navigateur.
- Le Service Worker utilise une nouvelle version de cache et ne supprime pas les anciens caches.

INSTALLATION DE TEST SUR GITHUB PAGES
1. Conserve impérativement ta sauvegarde JSON actuelle (athletica-sauvegarde.json) dans un endroit sûr. Ne supprime pas l'ancien ZIP 3.8.3.
2. Décompresse cette archive.
3. Ouvre le dossier athletica-4-0-beta et téléverse les six fichiers qu'il contient à la racine du dépôt GitHub, en remplaçant les fichiers homonymes : index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png et README.txt.
4. Fais le commit. Attends que GitHub Pages ait publié le changement, puis recharge le site.
5. Teste d'abord sans effacer les données du navigateur. La clé de stockage est conservée.

RETOUR À LA VERSION 3.8.3
- Pour revenir en arrière, décompresse ATHLETICA_3_8_3_ANALYSE_CARDIAQUE_FIT.zip et téléverse ses six fichiers à la racine du même dépôt, en remplaçant les fichiers homonymes, puis fais un commit.
- Ne vide pas le stockage local et ne désinstalle pas l'application. La version 3.8.3 utilise la même clé athletica-v1 et ignore les nouvelles annotations sans effacer les activités.
- Garde toujours une sauvegarde JSON indépendante avant et après les essais.

VALIDATION TECHNIQUE EFFECTUÉE POUR CETTE ARCHIVE
- Syntaxe JavaScript contrôlée avec Node.js.
- Analyseur de description testé sur les trois exemples principaux (10 min + 3 × 5 min/2 min + retour au calme ; 6 × 400 m/1 min 30 ; allure cible 4:30/km).
- Calculs de segments et de phases contrôlés sur des données FIT synthétiques.
- Pas de test réel sur Safari iPhone/iPad ni de nouveau test d'import FIT dans l'application publiée. L'affichage, le chargement du SDK Garmin et l'import réel doivent être vérifiés sur ton appareil avant de considérer cette bêta comme définitive.
