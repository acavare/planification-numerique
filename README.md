# Occlusion STL : mise en occlusion de modèles dentaires numériques

Application d'apprentissage pour manipuler et mettre en occlusion deux modèles dentaires numériques au format STL, maxillaire et mandibule : orientation des modèles, positionnement en classe I, recherche de l'intercuspidation sans interpénétration, simulation d'une expansion par coupe médiane, mesure des déplacements et des contacts. Elle s'adresse à l'enseignement et à la recherche en odontologie, en orthodontie et en chirurgie maxillo-faciale.

> **Outil pédagogique et de recherche. Ce n'est pas un dispositif médical** : il n'est destiné ni au diagnostic, ni à la planification d'un traitement, ni à la fabrication d'un dispositif pour un patient. Voir [Avertissement et mentions légales](#avertissement-et-mentions-légales).

L'application est le fichier `index.html` et fonctionne entièrement dans le navigateur, sans installation, sans compte et sans connexion. Aucun fichier ne quitte l'ordinateur car tout est calculé localement.

## Ouvrir l'application

Deux possibilités :

- En ligne, à l'adresse de la page GitHub Pages du dépôt (https://acavare.github.io/occlusion-stl/).
- Hors ligne, en téléchargeant le fichier `index.html`, puis en l'ouvrant d'un double-clic ou par clic droit, « Ouvrir avec » : Google Chrome, Safari (version 17.5 ou plus récente), Firefox ou Edge.

Les deux modèles se chargent ensemble, avec le bouton « Ouvrir les STL » ou en glissant les deux fichiers dans la fenêtre. Ils sont attribués d'après leur nom (maxillaire, upper, sup… / mandibule, lower, inf…), sinon dans l'ordre, et le bouton ⇄ les inverse. Sous la barre du haut, chaque modèle a un réglage d'opacité et une corbeille pour le retirer.

Pour essayer sans fichier, ajouter `#demo` à la fin de l'adresse : deux arcades synthétiques se chargent.

Dans la vue 3D, glisser dans le vide fait tourner la vue, le clic droit glissé la déplace et la molette zoome. Les boutons du bas donnent les vues de face, de profil droit et gauche, et les vues occlusales maxillaire et mandibulaire. Le bouton « ? » ouvre le mode d'emploi.

## Déroulé

### 1. Orienter les modèles

Cette étape sert aux empreintes brutes, mal orientées. Le premier outil de la colonne de gauche demande quatre clics sur l'un des modèles : le point inter-incisif, la ligne médiane au niveau des premières molaires (raphé médian au maxillaire ; à la mandibule, le point peut être placé dans le vide), puis les cuspides mésio-vestibulaires des deux premières molaires. Le plan sagittal médian passe par les deux premiers points, et le plan occlusal, perpendiculaire, passe par les deux cuspides. Les flèches, les vues et les mesures suivent ensuite ce repère.

### 2. Déplacer l'arcade mobile

L'arcade mobile se choisit dans le panneau de droite ou d'un clic sur le moulage. Des flèches entourent le modèle : une flèche droite pour une translation, une flèche courbe pour une rotation. Leur couleur indique l'axe : rouge pour le transversal, vert pour le sagittal, bleu pour le vertical.

- Glisser une flèche déplace l'arcade le long de cette seule flèche (avec Maj, cinq fois plus lentement).
- Cliquer une flèche ouvre une barre en bas de l'écran pour choisir le pas (0,05 à 1 mm, 0,1 à 2°) et avancer avec les boutons − et +. Les flèches du clavier font de même.
- Les rotations portent des noms cliniques : bascule frontale (roll), bascule sagittale (pitch) et rotation horizontale (yaw).

Quand « Déplacement libre » est coché, les modèles peuvent se traverser. Décoché, ils se manipulent comme deux modèles en plâtre tenus en main, sans interpénétration et sans blocage : au contact, l'arcade mobile reste au contact et suit les pentes cuspidiennes ; écartée, elle se déplace librement et glisse sur l'autre arcade dès qu'elle la touche. Le bouton « Au contact » rapproche l'arcade mobile le long de la verticale jusqu'au contact exact, ou l'écarte si les modèles se chevauchent.

### 3. Positionner en classe I

L'outil Classe I place l'arcade mobile à partir de paires de points qui doivent être en contact : un point sur la mandibule, puis le point du maxillaire qui doit le toucher. Le préréglage commence par la cuspide disto-vestibulaire de 46 dans la fosse centrale de 16, puis 36 et 26. Les pointes canines (43, 33) dans les embrasures 12-13 et 22-23, et les points inter-incisifs, sont facultatifs. Le préréglage « Points libres » accepte jusqu'à six paires.

Les deux vues occlusales présentent le côté droit du patient à gauche de l'écran, comme la vue de face, pour que les deux points d'une même paire se placent du même côté.

### 4. Optimiser l'occlusion

On choisit une option parmi trois, puis on clique sur « Optimiser ». Dans les trois cas, aucune interpénétration ne subsiste à la fin.

- **Interpénétrations** : les positions sagittale et transversale et la rotation horizontale sont conservées. Seules la hauteur et les bascules s'ajustent, pour supprimer les pénétrations en restant au contact.
- **Intercuspidation, glissement limité** (choix par défaut) : l'arcade mobile se ferme et glisse sur les pentes cuspidiennes jusqu'au maximum de contacts, près de la position de départ.
- **Intercuspidation, glissement large** : même principe, avec un glissement et des rotations plus amples.

### 5. Retoucher les modèles

- **Gomme** : frotter la zone qui déborde (bulle, artefact, socle), qui passe en rouge et disparaît au relâcher. Le diamètre va de 0,5 à 8 mm, et seules les faces visibles sont effacées.
- **Couper en deux** : deux clics sur la ligne médiane (entre les incisives centrales, puis au niveau des premières molaires, éventuellement dans le vide), ou le plan sagittal médian défini à l'orientation. La section est refermée : chaque hémi-moulage reste un volume plein.
- **Écarter les hémi-arcades**, dans le même panneau : flèches pour écarter ou rapprocher par pas de 0,5 mm, ou valeurs au clavier (de −10 à +25 mm). L'écartement peut être parallèle, postérieur seul (pivot incisif) ou antérieur seul (pivot molaire), et l'ouverture en V est affichée. L'arcade coupée se déplace ensuite d'un seul bloc, et « Recoller » revient au modèle d'origine.

Chaque retouche s'annule avec Ctrl+Z.

### 6. Mesurer

- Carte colorée des distances entre les arcades, de 0 à 3 mm, avec les pénétrations en bordeaux.
- Pénétration maximale, surface de contact (moins de 0,1 mm) et surface de chevauchement.
- Déplacement de l'arcade mobile depuis la position de départ : translations transversale, sagittale et verticale en millimètres, bascules et rotation en degrés.
- Grille millimétrée (carreaux de 1 mm, traits forts tous les 5 mm) dans le plan anatomique face à l'écran, centrée sur le point inter-incisif, pour chiffrer un décalage.

### 7. Exporter

« Exporter les deux arcades » produit un fichier .zip qui contient le maxillaire et la mandibule en position corrigée, en deux fichiers STL séparés, dans le repère d'origine des scans. Un modèle coupé est aussi fourni en deux hémi-moulages (`_hemi-droit`, `_hemi-gauche`, côtés du patient). Le menu voisin exporte une seule arcade.

## Clavier

| Touche | Action |
|---|---|
| Ctrl+Z | Annuler |
| Échap | Fermer l'outil en cours |
| ← → | Translation transversale |
| ↑ ↓ | Translation sagittale |
| PgUp PgDn | Translation verticale |
| Q D | Rotation horizontale |
| Z S | Bascule sagittale |
| A E | Bascule frontale |
| Maj | Pas cinq fois plus fin |
| ? | Mode d'emploi |

## Méthode

- **Contact le long de la verticale.** Chaque surface est projetée sur le plan occlusal (grille de 0,05 mm). On obtient pour chaque sommet l'écart vertical à l'autre arcade, donc la translation exacte qui amène au contact. Une pointe isolée de moins de 0,1 mm² (écharde de maillage) n'est pas prise en compte.
- **Glissement au contact.** Après chaque petit mouvement, l'arcade mobile est remontée ou redescendue le long de la verticale, juste au contact (jeu de 0,005 mm). Pendant le geste, seuls les sommets proches du contact sont suivis ; en fin de geste, tous les sommets des deux arcades sont contrôlés.
- **Optimisation.** Mise au contact, puis mise en place rigide sous une force de fermeture (moindres carrés de Gauss-Newton amortis, degrés de liberté et amplitude selon l'option), finition à pleine résolution et contact exact final.
- **Distances.** Distances signées entre les deux surfaces calculées avec un arbre de volumes englobants (three-mesh-bvh).
- **Classe I.** Moindres carrés pondérés par axe anatomique sur les paires de points, puis contact exact le long de la verticale.
- **Coupe.** Découpe exacte des triangles par le plan, contours de section refermés ; l'écartement combine une translation perpendiculaire au plan et une rotation autour d'un axe vertical (pivot incisif ou molaire).

## Précision et limites

- La précision des résultats dépend de la qualité des maillages et de celle des points placés par l'utilisateur.
- Le contact est cherché le long de la verticale du repère anatomique : des modèles mal orientés doivent d'abord passer par l'outil d'orientation.
- Les modèles sont rigides. Ni les mouvements mandibulaires (propulsion, diductions), ni les articulations temporo-mandibulaires, ni la mobilité dentaire ne sont simulés.
- Aucune validation clinique n'a été réalisée.

## Modifier l'application

- `index.html` : l'application complète, en un seul fichier (code, three.js 0.170.0, three-mesh-bvh 0.8.3 et polices intégrés).
- `src/` : les sources. `index.html` (interface), `app.js` (scène 3D et outils), `ui.js` (infobulles, mode d'emploi, mentions légales), `handles.js` (flèches), `occlusion.js` (calculs de contact et d'optimisation), `edit.js` (gomme, coupe, écartement), `demo.js` (arcades synthétiques). Cette version charge three.js et three-mesh-bvh depuis jsDelivr et les polices depuis Google Fonts. Elle s'ouvre par un serveur local, par exemple `python3 -m http.server` lancé dans `src/`, puis http://localhost:8000.
- `tools/build-standalone.mjs` reconstruit `index.html` à partir de `src/` :

```
npm i esbuild three@0.170.0 three-mesh-bvh@0.8.3
node tools/build-standalone.mjs
```

## Avertissement et mentions légales

- **Usage pédagogique et de recherche uniquement.** Occlusion STL n'est pas un dispositif médical au sens du règlement (UE) 2017/745. Il n'a ni marquage CE ni autorisation d'une autorité de santé (ANSM, FDA ou autre) et n'a fait l'objet d'aucune validation clinique. Il n'est destiné ni au diagnostic, ni à la planification ou au suivi d'un traitement, ni à la fabrication d'un dispositif pour un patient (gouttière, guide chirurgical…). Il ne se substitue pas au jugement clinique du praticien.
- **Pas d'usage commercial.** L'application est gratuite. Elle ne peut être ni vendue, ni louée, ni intégrée à un produit ou à un service payant. Toute utilisation commerciale demande l'accord écrit préalable de l'auteur.
- **Responsabilité.** L'application est fournie « en l'état », sans aucune garantie. Dans les limites permises par la loi, l'auteur ne peut être tenu responsable des conséquences de son utilisation. L'utilisateur est seul responsable de l'usage qu'il en fait et du respect des règles qui s'y appliquent, notamment pour les données de santé qu'il traite sur son ordinateur.
- **Données.** Les fichiers chargés sont lus et traités dans le navigateur et ne quittent jamais l'ordinateur. L'application ne collecte aucune donnée, n'utilise aucun cookie et ne demande aucun compte.
- **Développée avec Claude.** Le code et la documentation ont été écrits avec l'assistance de Claude, l'assistant d'intelligence artificielle d'Anthropic, à partir des demandes et des essais de l'auteur. Claude est une marque d'Anthropic ; cette application n'est ni éditée ni approuvée par Anthropic.

Ces mentions figurent aussi dans l'application, par le lien « Mentions légales » de l'écran d'accueil et du mode d'emploi.

## Auteur et licence

© 2026 Dr Anaïs Cavaré. Application développée avec l'assistance de Claude (Anthropic).

Diffusée sous licence [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) : usage libre et gratuit, avec mention de l'auteur. L'utilisation commerciale est interdite, et toute version modifiée doit être diffusée sous la même licence. Le texte complet de la licence figure dans le fichier `LICENSE`.

Composants tiers, qui gardent leur propre licence : three.js et three-mesh-bvh (licence MIT), polices Instrument Sans et Martian Mono (SIL Open Font License 1.1). Leurs textes de licence sont reproduits à la fin de `index.html` et dans `tools/fonts/`.

## English summary

Occlusion STL is a free, browser-based teaching and research tool to orient two digital dental models (STL files), bring them into occlusion without mesh interpenetration, simulate a midline split and expansion of an arch, and export the result. The interface is in French. Everything runs locally: no file leaves the computer. It is not a medical device and is not intended for clinical use. License: CC BY-NC-SA 4.0, no commercial use. Developed with the assistance of Claude (Anthropic).
