# grist-portail

Portail en interface DSFR : une page à menu qui rassemble les pages publiques des outils Grist (carte, graphe, consultation, réunions, management visuel, suivi de projets). Le portail ne lit rien lui-même : il affiche chaque page publique dans un cadre, avec le nom, le logo et le pied de page de la communauté.

Adresse stable de la page publique : `https://lab17bis.github.io/grist-portail/v1/`

Adresse du widget (configurateur, à ajouter dans Grist comme vue personnalisée, accès complet) : `https://lab17bis.github.io/grist-portail/v1/widget.html`

## Le configurer dans Grist

Le widget suit l'éditeur commun aux autres outils : nom et statut à gauche, quatre onglets au centre, *Enregistrer* à droite.

| Onglet | Rôle |
|---|---|
| **Réglages** | Page d'accueil facultative, puis les pages du menu : titre, outil et document Grist, ou adresse d'une page publique ; ordre, affichage, retrait. |
| **En-tête et pied** | Bloc-marque, logo, titre, pied de page. |
| **Aperçu** | Le portail complet, avec son en-tête et son pied de page (onglet ouvert par défaut). |
| **Publication** | Le lien de la page publique du portail. L'adresse du document est reprise de Grist ; le widget vérifie que le document, et celui de chaque page, est lisible sans compte, et signale la page dont le document est privé. |
| **Statistiques** | Les visites des pages du document : par jour, par heure, par page (voir « Statistiques de visite »). |

Les pages ne sont gardées qu'après un clic sur *Enregistrer*. L'aperçu reçoit la configuration par message : il n'a pas de limite de longueur, même avec un logo chargé comme fichier.

**Éditeur du widget ou page d'usage, avec le même lien.** Chaque vue Grist choisit ce qu'elle affiche (onglet *Publication*, rubrique *Affichage de cette vue Grist*) : l'**éditeur du widget** (affichage par défaut) ou la **page d'usage** (l'outil avec son en-tête et son pied de page, sans barre de réglages ; un lien *Éditer le widget*, en bas de page, rouvre l'éditeur). Après *Appliquer à cette vue*, cliquez sur *Enregistrer* en haut à droite de la vue Grist pour garder le choix. Pour avoir les deux dans un document, ajoutez deux vues Personnalisées avec la même adresse. Ce choix n'est pas une protection : les droits restent ceux du document (Partager, Permissions avancées).

À la première ouverture, le widget propose de créer la table `Portail_Onglets`. L'enregistrement écrit une ligne par page et les réglages de la page dans la colonne `Config_portail`.

### Exemple : une consultation publique

Deux pages : la page publique de [grist-consultation](https://github.com/lab17bis/grist-consultation) (outil « Consultation » et lien du document), puis la page publique d'un [grist-questionnaire](https://github.com/lab17bis/grist-questionnaire) branché sur la table des votes (« Une adresse de page publique »). Les personnes consultent les propositions, puis votent sans quitter la même adresse.

## Ce que permet le portail

- Un nom, un sous-titre, un logo, un bloc-marque facultatif et un pied de page.
- Une page d'accueil facultative (titre et paragraphes).
- Autant de pages que voulu, dans l'ordre voulu. Chaque page affiche la page publique d'un outil, intégrée sans son propre en-tête.
- Un lien « Ouvrir cette page seule » sur chaque page, pour l'ouvrir en plein écran.
- Un menu uniquement s'il y a plusieurs pages.

## Configurer

Le plus simple : ouvrir `configurer.html`. Le générateur produit un lien de portail prêt à partager et la configuration au format JSON. Il sait aussi reprendre une configuration existante, mais il ne garde rien : pour retrouver et modifier un portail, réglez-le dans Grist avec le widget, ou conservez le lien produit. Un portail lu depuis un document Grist qui ne contient aucune page affichable indique d'ouvrir le widget et d'enregistrer, sans renvoyer vers le générateur.

La configuration est lue, dans cet ordre, depuis :

| Source | Adresse | Usage |
|---|---|---|
| Lien | `index.html?c=<configuration encodée>` | Rien à héberger. Le lien porte toute la configuration. |
| Fichier distant | `index.html?config=<adresse d'un .json>` | Fichier hébergé ailleurs, accessible depuis un autre site. |
| Document Grist | `index.html?doc=<lien du document Grist public>` | La communauté modifie ses pages dans Grist. |
| Fichier voisin | `config.json` à côté de `index.html` | Copie du portail hébergée par la communauté. |

### Format de la configuration

```json
{
  "page": {
    "marque": "République\nfrançaise",
    "titre": "Nom du portail",
    "sousTitre": "Une phrase",
    "logo": { "src": "https://…", "alt": "Texte alternatif", "hauteur": 3 },
    "pied": { "texte": "", "liens": [{ "libelle": "Contact", "lien": "mailto:…" }], "mention": "", "accessibilite": "" }
  },
  "accueil": { "titre": "Bienvenue", "texte": "Premier paragraphe.\n\nSecond paragraphe." },
  "outils": { "carte": "adresse de la page publique de la carte, si elle est hébergée ailleurs" },
  "onglets": [
    { "titre": "Carte", "outil": "carte", "lien": "https://…/doc/IDENTIFIANT", "table": "Lieux" },
    { "titre": "Autre", "adresse": "https://…?public=1&doc=…" }
  ]
}
```

Une page se désigne de deux façons :

- **Outil et document** : `outil` (`carte`, `graphe`, `consultation`, `reunion`, `management`, `projets`), `lien` (document Grist partagé en lecture publique) et, pour la carte et le graphe, `table`. Les champs facultatifs `options` et `mappings` reprennent les réglages d'affichage de l'outil.
- **Adresse** : le lien de la page publique copié depuis l'onglet Publication de l'outil. Il conserve donc les réglages faits dans l'outil.

Une page sans `lien` valide ni `adresse` valide affiche un message d'erreur à la place du cadre. Seules les adresses `http` et `https` sont acceptées.

### Sites autorisés

Le portail n'affiche que les pages de son propre site et des sites des outils (par défaut `lab17bis.github.io`). Une page d'un autre site est refusée avec un message. Pour en autoriser un, la personne qui **héberge** le portail l'ajoute dans le fichier `config.json` placé à côté de `index.html` :

```json
{ "hotesAutorises": ["mon-site.exemple.fr"] }
```

Cette liste n'est lue que dans ce fichier. Une configuration passée dans l'adresse (`?c=`, `?config=`, `?doc=`) ne peut pas l'élargir : quelqu'un qui fabrique un lien vers le portail ne peut donc pas y faire apparaître la page d'un site de son choix. La même règle s'applique à la clé `outils`, qui remplace l'adresse d'un outil.

### Configurer dans un document Grist

Créer une table `Portail_Onglets` avec les colonnes :

| Colonne | Type | Contenu |
|---|---|---|
| `Titre` | Texte | Titre de la page |
| `Outil` | Texte ou choix | `carte`, `graphe`, `consultation`, `reunion`, `management`, `projets` |
| `Lien` | Texte | Lien du document Grist public |
| `Table` | Texte | Table à afficher (carte, graphe) |
| `Adresse` | Texte | Lien de page publique (à la place d'`Outil` et `Lien`) |
| `Options`, `Mappings` | Texte | Réglages au format JSON (facultatif) |
| `Ordre` | Numérique | Ordre dans le menu |
| `Actif` | Oui/Non | Décocher pour masquer la page |

Les réglages de la page (`page`, `accueil`, `outils`) se placent au format JSON dans la **description** d'une colonne nommée `Config_portail` de cette table. Le document doit être partagé en lecture publique.

## Ce qui devient public

Le portail n'ajoute aucune protection aux données : il affiche ce que chaque page publique affiche. Avant de publier, vérifiez dans chaque document les règles d'accès Grist (colonnes personnelles, adresses de courriel, votes nominatifs).

## Tests

```bash
(cd v1 && python3 -m http.server 8784 &)
CHROME=/usr/bin/google-chrome python3 tests/test_portail.py
```

Les pages des outils et le document Grist sont simulés.

## Statistiques de visite

L'onglet *Statistiques* de l'éditeur compte les affichages des pages du document : pages publiques et vues dans Grist. Il donne le nombre de visites par jour (ou par mois), les heures les plus fréquentées, le détail par page, et permet de filtrer par page et par type d'affichage.

- **Mise en route, une fois par document** : *Créer le compteur de visites* ajoute une table `Visites` (moment, outil, page, contexte) et une page « Formulaire des visites », publiée ; il reste à copier le lien de ce formulaire (bouton *Copier le lien* de la page) et à le coller dans l'onglet. Tous les widgets du document partagent ensuite ce compteur.
- **Rien d'identifiant** : ni adresse IP, ni cookie, ni identifiant, rien n'est gardé dans le navigateur. Le moment de la visite est posé par Grist à l'arrivée de la ligne. Chaque affichage passe par le formulaire publié (droit d'ajout seul) : il n'apparaît pas dans l'historique d'annulation des personnes connectées, et une personne en lecture seule est comptée.
- **Ce qui n'est pas compté** : les robots qui se déclarent, les navigateurs pilotés par un programme, les pages jamais affichées à l'écran (onglet en arrière-plan, préchargement) et celles restées moins de 3 secondes sans aucune action. Une page compte une fois par chargement ; une personne qui revient trois fois compte trois fois.
- **Détail par élément (facultatif)** : pour un document dont la table `Visites` existe déjà, le bouton *Activer le suivi détaillé* de l'onglet ajoute deux colonnes, `Action` et `Element`, à la table et au formulaire des visites (rien d'existant n'est modifié ; un document créé ensuite les a d'emblée). L'outil compte alors, élément par élément, les consultations (une fois par chargement de la page), les téléchargements et les clics sur un lien, et l'onglet affiche un classement « Par élément ». Rien d'identifiant, comme pour les pages. Une case règle le détail pour chaque outil du document : cochée par défaut pour grist-catalogue, grist-consultation et grist-portail, décochée pour les autres. Ce qui est compté dépend de l'outil : fiches et téléchargements du catalogue, consultations et propositions, pages du portail.
- **Réglages** : compter ou non les vues dans Grist ; effacer les visites de plus de 13 mois.
- C'est un indicateur, pas une mesure exacte : un robot qui imite un navigateur peut être compté, et une ligne peut être ajoutée à la main par le lien du formulaire. Le code est commun à tous les widgets (`commun/visites.js`).

## Version stable et version d'essai

L'adresse `…/v1/` est la version stable : c'est la seule à utiliser dans un document en service. L'adresse sans numéro suit la version en cours et sert à essayer les nouveautés.

### Annoncer une nouvelle version

Le fichier `versions.json`, à la racine du dépôt, permet d'annoncer une future version (`v2/`) aux documents en service. Tant que `proposer` vaut `false`, rien ne s'affiche. Une fois à `true`, les propriétaires d'un document voient un bandeau dans l'éditeur du widget : ils lisent les nouveautés, puis changent de version d'un clic, pour ce widget ou pour tous ceux du document. Seule l'adresse du widget change dans les vues ; les données, les tables, les réglages et les règles d'accès restent en place, et le retour en arrière est possible. Le format du fichier est décrit au début de `commun/migration.js`.

Pour publier une nouvelle version stable : essayez d'abord à l'adresse sans numéro, puis lancez `sh outils/publier-version.sh 1` (ou `2` pour une version qui change les tables). Le script contrôle les pages, copie la version, pose une étiquette et publie. En cas de problème, `sh outils/revenir-version.sh <étiquette>` (ou `<commit> 1`) remet la version stable dans un état antérieur.

## Licence

Voir `v1/LICENSE`. Le DSFR (`v1/vendor/dsfr`) est distribué sous sa propre licence.

Widget conçu par le Lab 17 bis, le laboratoire d'innovation publique de l'académie de Reims.
