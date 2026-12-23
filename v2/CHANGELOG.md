# Journal des modifications

Les adresses `/v1/` ne changent pas : chaque version ajoute ou corrige, sans retirer ce qui existe.

## Version 2, 2026-12-23

- Version 2 : une nouvelle adresse, `v2/`. La version 1 reste en service, inchangée. Pour changer, remplacez `v1` par `v2` dans l'adresse du widget ; tables et réglages sont repris tels quels.
- Les outils proposés ouvrent leur page en version 2.
- Bandeau de chiffres des statistiques harmonisé dans tous les widgets : même présentation, mêmes repères au téléphone et en thème sombre.

## 2026-12-23

- Pages Consultation, Management visuel et Suivi de projets choisies « par outil » : elles restaient sur « Chargement… », la table attendue est maintenant transmise.
- Tableau plus large que l'écran : il défile aussi au clavier dans Safari.
- Budget, Catalogue, Graphiques et Questionnaire s'ajoutent à la liste des outils.
- Page d'accueil : une tuile par page, avec une phrase de présentation facultative (case pour les masquer). La colonne `Description` n'est ajoutée à la table que si une phrase est saisie.
- Un questionnaire peut être envoyé depuis le portail (formulaires permis dans la page intégrée).
- Démonstration : `index.html?demo`.
- Clavier et lecteurs d'écran : à chaque changement d'écran, le titre reçoit le focus ; il est repris dans le titre de l'onglet du navigateur. Seuls les messages courts sont annoncés, pas la page entière.
- Thème clair, sombre ou automatique : un seul choix dans le pied de page, commun à tous les widgets.
- Pied de page : liens obligatoires (mentions légales, données personnelles, cookies) et déclaration d'accessibilité à renseigner dans « En-tête et pied » ; la déclaration suit le modèle officiel et s'affiche depuis la mention du pied de page. L'onglet Publication signale ce qui manque pour une page publique.
- Volets dépliants : présentation de l'accordéon du DSFR.
- Navigation principale du DSFR, sur une seule ligne, y compris sur téléphone.
- Éditeur : la barre et ses rubriques suivent le DSFR (navigation principale, puis onglets posés sur le panneau) ; « Enregistrer » est centré dans sa ligne ; sur un écran étroit, la navigation passe dessous et défile.

## 2026-12-22 (corrections issues de l'audit)
- Réglages : fermer ou recharger la page avec des réglages non enregistrés demande une confirmation. (Changer de page dans Grist retire le widget sans prévenir : aucun widget ne peut l'empêcher.)
- Accessibilité des réglages : la rubrique ouverte est annoncée comme titre et comme zone principale de la page.
- Téléphone : les sous-rubriques des réglages s'affichent sous les onglets, et non plus au-dessus ; plus de débordement en largeur.
- Pages publiques : un bandeau prévient quand le document affiché est hébergé sur un serveur qui n'est pas reconnu comme un serveur de l'administration (`commun/instances.js`). Rien n'est bloqué. Copie hébergée ailleurs : ajoutez votre serveur à la liste.
- Politique de sécurité : jsDelivr n'est plus autorisé.
- Publication : contrôle rapide des pages (`tests/test_fumee.py`), étiquette à chaque version stable (`outils/publier-version.sh`) et retour arrière (`outils/revenir-version.sh`).

## 2026-12-18 (détail du compteur de visites)
- Compteur de visites : `commun/visites.js` recopié (nouvel appel facultatif `VisitesLab.evenement()` pour compter une action sur un élément ; colonnes `Action` et `Element` de la table `Visites`, ajoutées par le bouton *Activer le suivi détaillé* de l'onglet Statistiques ; un document sans ces colonnes continue de fonctionner tel quel).
- Détail par élément : chaque page du menu affichée et chaque clic sur « Ouvrir cette page seule » sont comptés sous le titre de la page. L'aperçu de l'éditeur ne compte rien. L'onglet *Statistiques* de l'éditeur propose le suivi détaillé (nouvelle option `detail` de `commun/configuration.js`).

## 2026-12-15 (Correctif éditeur de page)
- Éditeur de page (bloc-marque, boutons, pied) : un clic sur un bouton n'est plus perdu quand un champ de saisie d'image vient de perdre le focus

## 2026-12-09 (espacement et débordements)
- Mise en page : correction d'un défaut qui collait ou faisait chevaucher les champs, cases à cocher et boutons. Dans un volet repliable (`<details>`), Chrome récent faisait déborder chaque champ de 2 rem sur son voisin ; les champs gardent maintenant leur largeur. Les cases à cocher qui se suivent, un champ suivi d'un bouton et les grilles de champs ont un espacement régulier (fichier partagé `commun/espacement.css`).
- Écrans étroits (520 px et moins) : plus de défilement horizontal de la page ; les onglets de la barre passent sur leur propre ligne et défilent, les tableaux défilent dans leur cadre.


## 2026-12-03 (statistiques de visite)
- Onglet *Statistiques* dans l'éditeur : visites des pages du document (pages publiques et vues dans Grist) par jour ou par mois, par heure et par page. Compteur commun à tous les widgets (`commun/visites.js`) : une table `Visites` et un formulaire publié (droit d'ajout seul), créés d'un clic ; rien qui identifie une personne (ni adresse, ni cookie) ; robots déclarés, navigateurs pilotés et pages restées moins de 3 secondes sans action non comptés. Facultatif : sans mise en route, rien ne change. Le formulaire technique créé porte un titre explicite (« Compteur de visites », à ne pas remplir).

## 2026-12-01 (portail vide, vérification des pages)
- Un portail lu depuis un document Grist lisible mais sans page affichable indique quoi faire (ouvrir le widget, ajouter des pages, Enregistrer ; pages masquées signalées) au lieu de renvoyer vers le générateur, qui ne garde rien.
- Onglet Publication : la vérification porte aussi sur le document de chaque page et nomme celles qui resteraient vides pour les visiteurs.

## 2026-12-01 (aperçu, publication et aides)
- Correction : « URL trop long » dans l'éditeur quand un logo ou beaucoup de pages étaient réglés. L'aperçu reçoit désormais la configuration par message, plus dans l'adresse.
- Onglet Publication : l'adresse du document est reprise automatiquement depuis Grist, le widget vérifie que le document est lisible sans compte, et l'adresse du portail à diffuser s'affiche tout de suite.
- Onglet Réglages : rappel qu'il faut cliquer sur Enregistrer pour conserver les pages.
- Générateur (configurer.html) : bandeau précisant qu'il ne garde rien, et message clair quand le lien est trop long (logo chargé depuis un fichier).

## 2026-11-28 (statut de l'éditeur)
- Barre de l'éditeur : le statut affiche « Non enregistré » (au lieu de « Modifications non enregistrées »), plus court ; la barre ne passe plus sur deux lignes sur un écran étroit.

## 2026-11-27 (accès au document)
- Barre de l'éditeur : le nom du widget et son statut restent sur une ligne ; la barre ne change plus de hauteur quand le statut passe à « non enregistré ».
- Dans Grist, quand le widget ne peut pas lire le document (accès complet non accordé, ou compte sans droit de lecture), un message le dit et indique quoi faire, au lieu d'un outil vide ou d'un écran d'installation. Contrôle commun, dans `commun/barre.js`.

## 2026-11-27 (barre commune de l'éditeur)
- Barre commune à tous les widgets (fichier partagé `commun/barre.js` et `commun/barre.css`) : nom du widget et statut à gauche, onglets Réglages, En-tête et pied, Aperçu, Publication au centre, Enregistrer à droite ; barre collante en haut de l'écran.
- L'outil n'a plus d'onglet à son nom : il s'utilise dans l'Aperçu, ouvert par défaut, avec l'en-tête et le pied de page (affichés une seule fois). Les rubriques propres à l'outil sont des sous-onglets de Réglages quand il y en a plusieurs.
- Liens et boutons « Réglages » ou « Configurer » de l'outil masqués : la barre suffit.
- Même lien, deux affichages : chaque vue Grist choisit, dans Publication, l'éditeur du widget ou la page d'usage (l'outil avec son en-tête et son pied, sans barre, avec un lien « Éditer le widget »). Le choix est une option de la vue Grist ; par défaut, l'éditeur s'affiche comme avant.
- Affichage de la vue : après « Appliquer à cette vue », un texte rappelle de cliquer sur Enregistrer en haut de la vue Grist pour garder le choix (vérifié dans Grist).

## 2026-11-27 (remise à niveau)
- Fichiers communs de la barre de réglages remis au niveau des autres outils : bouton Enregistrer aligné et place réservée, pastille Enregistré visible partout, onglets centrés, lien réservé aux personnes invitées dans Publication, adresse à identifiant long refusée.
- Dépôt rangé comme les autres : le code de travail est à la racine, `v1/` est la copie figée par `outils/figer-version.sh 1`. Les adresses `/v1/` ne changent pas ; la racine ouvre désormais le portail au lieu de rediriger.

## 2026-11-26 (style commun de configuration)

### Corrigé
- Configuration : sur l'onglet de l'outil, le style commun masquait par erreur tout champ dont l'identifiant finit par « -etat » (dans grist-projet : le filtre « État » de la banque et la liste « État » du formulaire de projet). Seul le badge « Enregistré » de la barre est maintenant masqué. Rien à refaire : rechargez la page.

## 2026-11-26 (configurateur dans Grist)

### Ajouté
- Widget `widget.html` : configurateur du portail dans Grist, avec la page de configuration commune (Portail, Pages, En-tête et pied, Aperçu, Publication). Création de la table `Portail_Onglets` à la première ouverture ; pages ajoutées, ordonnées, retirées ; lien de publication construit.
- Paramètre `integre=1` sur la page du portail : retire l'en-tête et le pied de page (utilisé par la vue du widget).

### Inchangé
- La page publique `index.html`, ses adresses et ses sources de configuration (`?c=`, `?config=`, `?doc=`, `config.json`).

## 2026-11-25 (mention de conception)

### Ajouté
- Mention discrète en pied de page, sur l'outil comme sur ses pages publiques : « Widget conçu par le Lab 17 bis, le laboratoire d'innovation publique de l'académie de Reims ».

## 2026-11-25 (sites autorisés)

### Sécurité
- Le portail n'affiche plus que les pages de son propre site et des sites des outils. Un autre site doit être ajouté par la personne qui héberge le portail, dans `config.json` (clé `hotesAutorises`). Une adresse fabriquée (`?c=`, `?config=`, `?doc=`) ne peut ni intégrer la page d'un site quelconque, ni détourner l'adresse d'un outil.

## 2026-11-25 (audit de sécurité)

### Sécurité
- Les liens venant des données ou des réglages sont vérifiés par le navigateur lui-même : une adresse déguisée (« java⇥script: » avec tabulation, retour à la ligne ou caractère de contrôle) n'est plus acceptée. Elle permettait, sur le portail, d'exécuter du script au clic depuis une adresse fabriquée.
- Politique de sécurité de contenu stricte : seuls les scripts du site, l'API Grist et les scripts de la page connus par leur empreinte peuvent s'exécuter. L'évaluation de texte (« unsafe-eval ») reste permise : l'API officielle de Grist en a besoin (sans elle, les widgets restaient bloqués sur « Chargement… » dans Grist le 25/11 au matin). Un script injecté (lien javascript:, attribut onerror…) est bloqué même si un filtre le laissait passer.
- Page publique : message clair si le document Grist est injoignable (au lieu de « Failed to fetch »).

## 2026-11-24 (durcissement)

### Sécurité
- Les pages ajoutent une politique de sécurité de contenu minimale (pas d'objets embarqués, pas de balise base).
- Les pages publiques n'acceptent plus qu'un lien de document Grist en https (http seulement pour localhost, en développement).

## 2026-11-24 (message de lecture publique)

### Corrigé
- Page publique : quand une table est masquée par les règles d'accès du document, le message nomme la table et explique la cause (erreur 403), au lieu de demander si le document est partagé. Comportement vérifié sur un vrai document Grist : une table refusée au public répond 403, une colonne refusée disparaît des lignes, les personnes connectées gardent leurs droits.

## 2026-11-24

### Ajouté
- Première version du portail : page DSFR à menu qui intègre les pages publiques de la carte, du graphe, de la consultation, des réunions, du management visuel et du suivi de projets.
- Nom, sous-titre, logo, bloc-marque, pied de page et page d'accueil réglables.
- Configuration par lien (`?c=`), par fichier (`?config=` ou `config.json`) ou par document Grist (`?doc=`, table `Portail_Onglets`).
- Générateur `configurer.html` : formulaire, lien prêt à partager, configuration JSON, reprise d'une configuration existante.
- Chaque page peut s'ouvrir seule par un lien « Ouvrir cette page seule ».
- Une table masquée par les règles d'accès du document de configuration n'empêche plus de lire les autres.
