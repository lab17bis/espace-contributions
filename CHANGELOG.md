# Journal des modifications

Les fichiers publiés ne sont jamais retirés : chaque version ajoute ou corrige, sans casser l'existant.

## 2026-12-24 (consultation)
- Fichiers `.grist` : la table `Propositions` contient la colonne `Sans_vote`. Le widget de consultation n'affiche plus d'avertissement à l'ouverture d'un espace neuf. Un document déjà installé n'a rien à refaire : le bouton du message l'ajoute.

## 2026-12-15 (pages éditeur)
- Fichiers `.grist` : les pages qui ouvrent un widget en mode éditeur s'appellent désormais « Éditeur … » (par exemple *Éditeur de l'annuaire*), comme les pages *Éditeur des indicateurs* ou *Éditeur des ressources*. Les pages de lecture (catalogue, tableau de bord) gardent leur nom. Seul le nom des pages change : un document déjà installé n'est pas touché.

## 2026-12-03 (formulaire de vote)
- README : le widget crée lui-même le formulaire de vote (table `Votes_publics`) et son questionnaire ; le lien du formulaire publié se colle dans le widget, qui le vérifie. Un formulaire de dépôt n'est pas un formulaire de vote.
- Les fichiers `.grist` ne changent pas : le contrôle du vote s'active dans le widget.

## 2026-12-03 (statistiques de visite)
- Les widgets de l'espace ont un onglet *Statistiques* : visites des pages du document, sans rien qui identifie une personne.
- Les fichiers `.grist` ne changent pas : les nouveautés viennent des widgets.

## 2026-11-28 (vote public)
- README : la page de vote (grist-questionnaire) se branche sur la table `Votes_publics`, jamais sur `Votes` (correction de sécurité de grist-consultation).

## 2026-11-28 (noms des éditeurs)
- Les pages de réglage s'appellent désormais « Éditeur des indicateurs », « Éditeur des ressources », « Éditeur de l'offre de service », « Éditeur du questionnaire » (au lieu de « Régler … » et « Concevoir le questionnaire »), et chaque vue de configuration a pour titre « Éditeur du widget ». Fichiers .grist (vide et exemple) et README mis à jour ; aucune table ni aucun réglage ne change.

## 2026-11-26 (correctifs des widgets)

### Corrigé
- Correctifs des widgets utilisés par cet espace, pris en compte sans rien réinstaller (rechargez la page) :
  - style commun de configuration (grist-consultation) : il ne masque plus que le badge « Enregistré » sur l'onglet de l'outil.

### Ajouté
- Brancher un outil sur un document qui a déjà ses propres tables (grist-consultation) : si une table du même nom existe sans toutes les colonnes attendues, l'outil le signale et propose de les ajouter, avec le conseil de renommer d'abord une colonne qui porte la même information sous un autre nom. Rien à refaire dans cet espace : ses tables sont complètes.

## 2026-11-26 (questionnaire et vote public)

### Modifié
- Documentation : le widget grist-questionnaire sait maintenant classer par ordre (glisser-déposer), proposer un tableau de choix, un choix « Autre », des bornes de choix, une réponse par défaut, un ordre aléatoire, des types lien, heure et date et heure, et intégrer image, son, vidéo et PDF. Ces options sont facultatives et déjà disponibles dans cet espace (le widget est lu à l'adresse stable `/v1/`). Le vote public a désormais cinq niveaux d'identification au choix par consultation (ouvert, courriel déclaré, code commun, code individuel, compte Grist) ; un document déjà installé se met à jour d'un clic dans les réglages. Aucun changement dans les fichiers `.grist`.

## 2026-11-26

### Modifié
- Documentation : les deux façons de voter (identifié dans Grist, public par code), ce que montre la page publique, et l'affichage d'une page sans menus Grist. Aucun changement dans les fichiers `.grist`.

## 2026-11-24

### Modifié
- Documentation : l'outil de consultation s'appelle désormais `grist-consultation` (ancien nom `grist-decision`).
- Les fichiers `.grist` à importer pointent vers `lab17bis.github.io/grist-consultation/v1/` (ancienne adresse `grist-decision`), images d'exemple comprises.
- Les nouvelles tables Consultations reçoivent la colonne `Config_consultation` (les documents existants gardent `Config_decision`, toujours lue).
