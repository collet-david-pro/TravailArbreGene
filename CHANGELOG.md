# Journal des versions

Toutes les versions sont téléchargeables depuis la page [Releases](https://github.com/collet-david-pro/TravailArbreGene/releases) du dépôt.

## 1.1.4 — 2026-12-04

### Seconde surprise

- 🎖️ **Mode militaire** : si une personne du dossier a pour prénom « Fusil » (peu importe les majuscules, les accents, les espaces autour ou le reste de la fiche), l'application passe en tenue de camouflage : fond camouflage, police pochoir, kaki, olive et laiton, bandeau à rayures de signalisation, fenêtres tamponnées « Confidentiel », et la silhouette d'un fusil en fond, à 30 % d'opacité. Comme pour la licorne, le changement est purement visuel : il ne touche ni les données, ni les PDF, ni les images exportées. Si une « Licorne » et un « Fusil » sont dans le même dossier, la licorne l'emporte.
- Image du fusil : « SVT-40 rifle silhouette.svg », [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SVT-40_rifle_silhouette.svg), domaine public (CC0). Elle est intégrée au fichier : l'outil reste 100 % hors ligne.

## 1.1.3 — 2026-12-04

### Surprise

- 🦄 **Mode licorne** : si une personne du dossier a pour prénom « Licorne » (peu importe les majuscules, les accents, les espaces autour ou le reste de la fiche), l'application se pare de paillettes et de couleurs arc-en-ciel, avec une grande licorne multicolore en fond, à 30 % d'opacité. Le changement est purement visuel : il ne touche ni les données, ni les PDF, ni les images exportées. Renommer la personne suffit à revenir au style normal. Les animations sont coupées si le système demande de réduire les animations.
- Image de licorne : « Einhorn-Grafik.svg », [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Einhorn-Grafik.svg), domaine public (CC0). Elle est intégrée au fichier : l'outil reste 100 % hors ligne.

## 1.1.2 — 2026-12-04

- **Date de naissance sur le génogramme** : sous le nom, la date de naissance s'affiche à côté de l'âge quand elle est renseignée (« 14 ans · 04/03/2012 »).
- **Anonymisation** : la date de naissance est retirée des PDF et images anonymisés ; seul l'âge reste.

## 1.1.1 — 2026-11-26

- **Arbre effondré corrigé** : quand une personne avait plusieurs ex et que l'un d'eux avait lui-même plusieurs conjoints, certaines personnes n'étaient pas placées et tout l'arbre s'empilait à gauche.
- **Unions en arc** : les unions entre personnes qui ne peuvent pas être côte à côte sont tracées en arc au-dessus des symboles, chacune à sa hauteur, sans se toucher.
- **Enfants de ces unions** : leur trait descend dans un espace libre, sans se confondre avec la descendance d'un autre couple.
- **Garde-fou** : une union ou un groupe parental entre un ascendant et son descendant est refusé ; un fichier qui en contiendrait déjà s'affiche correctement.

## 1.1.0 — 2026-11-26

- **Lien « biologique, sans reconnaissance »** pour le parent qui n'a pas reconnu l'enfant (trait tiret-point-point).
- **Placement d'un enfant qui a plusieurs familles** : automatique, biologique, adoptive, famille d'accueil, beaux-parents ou entre tous ; tous les traits restent dessinés.
- **Groupe parental** : trois parents ou plus d'une même fratrie, côte à côte, reliés par une accolade.
- **Édition dans l'arbre** : un clic sur un trait permet de changer le type du lien ou de le supprimer.
- **Affichage** : plus de trait d'union derrière une autre personne ; parents biologiques d'un enfant adopté placés juste au-dessus de lui ; traits arrivant sur un même enfant décalés.

## 1.0.0 — 2026-11-21

Première version complète : saisie guidée, arbre automatique, parents inconnus remplaçables, situation administrative, date de référence, foyers, relations, vue centrée, export PDF, image et synthèse texte, anonymisation, 100 % hors ligne.
