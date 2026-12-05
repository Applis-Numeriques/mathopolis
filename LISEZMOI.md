# Mathopolis – mise en ligne sur GitHub Pages

## Contenu du dossier
- `index.html` : la page de l'application
- `app.js` : le fonctionnement (leçons, exercices, défi chrono, coloriages, programmes, bilans)
- `data.js` : les 22 leçons et exercices repris des parcours Éléa
- `style.css`, `Lexend.ttf` : l'apparence et la police
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` : pour installer l'appli sur téléphone ou tablette et l'utiliser hors connexion

## Mise en ligne
1. Créer un dépôt GitHub, par exemple `mathmalin`.
2. Y déposer **tous les fichiers** de ce dossier, à la racine du dépôt.
3. Aller dans Settings → Pages, choisir la branche `main` et le dossier `/ (root)`, puis enregistrer.
4. Après une minute environ, l'appli est en ligne à l'adresse `https://<ton-identifiant>.github.io/mathmalin/`.

## Installer l'appli sur un appareil
- Android (Chrome) : menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».
- iPhone et iPad (Safari) : bouton Partager → « Sur l'écran d'accueil ».

## Suivi des élèves
- L'appli s'ouvre directement, sans connexion (mode invité). Le bouton « Me connecter avec mon pseudo » de l'accueil permet de choisir son pseudo (eleve01 à eleve15). Ce qui a été fait en mode invité est alors ajouté au pseudo. La progression est enregistrée sur l'appareil utilisé.
- Dans « Mon bilan », l'élève copie son **code bilan** et te l'envoie, par exemple par la messagerie de l'ENT.
- Le lien « Espace enseignant », en bas de chaque page, permet de coller tous les codes reçus. Il affiche le bilan de la classe, et tu peux copier les résultats vers ton tableur ou les télécharger en CSV.

## Mettre à jour
Remplacer les fichiers dans le dépôt. Les appareils récupèrent la nouvelle version à la connexion suivante.

## Demande au robot (aide par mots-clés)
- Un bouton « 🦊 Une question ? », en bas à droite de chaque page, et une tuile sur l'accueil ouvrent une discussion.
- L'élève écrit sa question avec ses mots. L'appli repère les mots-clés (périmètre, rectangle, convertir, rayon…), même avec des fautes d'accent ou d'orthographe légères, et affiche le rappel de leçon correspondant avec un exemple, un bouton vers la leçon complète et un bouton pour s'entraîner.
- Tout fonctionne hors connexion : il n'y a pas d'intelligence artificielle, seulement une liste de sujets et de mots-clés (fichier `app.js`, partie « Base de connaissances du robot »).
- Les 15 dernières questions de chaque élève sont incluses dans son code bilan. Dans l'Espace enseignant, tu vois les questions « non comprises » et celles pour lesquelles le rappel n'a « pas aidé » : ce sont des blocages à reprendre en classe.

## Programme complet (version 3 : cycles 3 et 4)
- L'accueil propose les classes 6e, 5e, 4e et 3e (69 chapitres).
- Le robot propose aussi les chapitres du programme complet qui correspondent à la question.
- Nouveau logo : robot « origami ».
- Chaque chapitre : leçon à découvrir (mots cachés), puis 3 niveaux de 8 questions générées au hasard : les questions changent à chaque essai.
- Le code bilan contient aussi les chapitres du programme travaillés ; l'espace enseignant les affiche.
- Coloriage magique : deux niveaux en plus (Priorités, Expert) et 4 grands dessins 12 × 12.
- Programmes de construction : 7 programmes « Expert (6e) » (médiatrice, cercle circonscrit, symétrie axiale, bissectrice, triangle isocèle dans un cercle, parallélogramme par ses diagonales, rectangle penché).
- Le fichier Mathopolis_test.html contient toute l'appli dans un seul fichier, pour la tester sans la mettre en ligne (non installable).

## Parcours personnalisés
- Accueil, « Mes parcours » : deux exemples (Bilan de 6e, Révision brevet) et les parcours ajoutés par l'élève (bouton « Ajouter un parcours » + code MMP1-…).
- Espace enseignant, « Parcours personnalisés » : créer, modifier, dupliquer (y compris les exemples), supprimer, partager (code ou lien direct …#/pi/CODE).
- Un parcours mélange des chapitres de toutes les classes, des coloriages (avec le niveau), des constructions et le défi chrono, avec des titres de partie.
- Les parcours créés sont enregistrés sur l'appareil de l'enseignant ; le code contient tout le parcours.
- « Progression dans un parcours » : après avoir collé les codes bilan, tableau élève × étape.

## Codes courts
- Code bilan : B-XXXX-XXXX… (environ 15 caractères pour un élève qui débute, environ 40 avec une dizaine de thèmes ou chapitres). Le code complet (avec les questions au robot) reste disponible sous « Code complet ».
- Code de parcours : P-XXXX-… (environ 13 caractères pour 5 étapes sans nom ; le nom et les titres libres allongent le code). Les exemples intégrés ont un code de 3 caractères (Révision brevet : P-4WX).
- Alphabet sans 0, O, 1, I, L ; tirets, espaces et minuscules acceptés ; le dernier caractère détecte les fautes de frappe.
- Les anciens codes (MM1-…, MMP1-…) restent acceptés.
- Pour garder les codes valables d'une version à l'autre : ajouter les nouveaux chapitres, dessins et programmes à la fin des listes, sans changer l'ordre des anciens.


## Mode Exploration (nouveau)
- Accès : bandeau « Exploration » sur l'accueil (nécessite un pseudo).
- Test de départ de 10 questions adaptatives, ou choix direct de la classe.
- Mondes de 10 étapes (5 questions chacune), la 10e est un défi qui mélange les notions du monde.
- 3 bonnes réponses minimum pour valider une étape ; pas de vies ni de chrono.
- Les notions ratées reviennent en révision 2 mondes plus tard (🔁).
- Fin de monde : badge, pièce (ou nouveau robot tous les 4 mondes), question « Facile / Moyen / Difficile » qui ajuste le monde suivant.
- 10 mondes : le centre-ville, l'usine, le métro, le port, le chantier, le laboratoire, les toits la nuit, la gare, le data center, la station spatiale. Ils reviennent ensuite avec un numéro (II, III…).
- Espace enseignant : création d'un code classe C-XXXX (classes autorisées, calculatrice et brouillon activés ou non). L'élève le tape dans Exploration › ⚙️ Réglages.
- Le code bilan contient le monde atteint et le niveau ; ils apparaissent dans le tableau enseignant.
