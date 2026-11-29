# README : Site de mariage Yoshua & Marie

Ce fichier explique le projet à une autre IA (ou à un développeur) qui reprendrait le travail.

## Résumé
Site d'invitation de mariage, **une seule page, pensée pour téléphone** (colonne de 480 px max, centrée sur ordinateur).
Aucun framework ni build : un seul fichier `index.html` (HTML + CSS + JS), plus un dossier `assets/`.

## Contenu du dossier
- `index.html` : toute la page (styles dans `<style>`, script dans `<script>` à la fin).
- `assets/couple.jpg` : photo du couple, utilisée dans l'en-tête.
- `assets/apercu.jpg` (1200 × 630), `assets/favicon.svg`, `assets/favicon.png`, `assets/apple-touch-icon.png` : aperçu WhatsApp et icône d'onglet.
- `README.md` : ce fichier.

Version en ligne : https://claude.ai/artifact/Ppii5VvpQiYSr9LbRPiGLi
Dans cette version, la photo est servie depuis le stockage de la page (`/_blob/<id>`). Dans `index.html` de ce dossier, le chemin est remplacé par `assets/couple.jpg`.

## Informations du mariage (source : le faire-part)
- Mariés : **Yoshua Wassolu Merci** et **Zawadi Polesha Marie**
- Date : samedi **26 décembre 2026**, à partir de **11h**
- Lieu : église CEP Najoth Rama, Camp Six
- Familles : Wassolu Bangwa et Mama Mwajuma Barume / Papa Polesha Victor et Maman Wabiwa Geneviève
- Contribution financière souhaitée avant le **5 décembre**
- Contacts famille : 0842884066, 0993503787 (dernier chiffre à vérifier), 0994323920 (indicatif +243)

## Design actuel (inspiré de la maquette « bordeaux + crème + roses »)
- Alternance de blocs **bordeaux** (`.w`) et **crème** (`.c`), séparés par des bandeaux de **roses dessinées en SVG** (symbole `#roses`, rose `#rs`). `.s1` = bordeaux vers crème, `.s2` = crème vers bordeaux (bandeau retourné).
- Titres de section : mot en écriture manuscrite pâle (`.ttl i`) au-dessus d'un titre en majuscules, puis séparateur avec cœur (`.dv`), puis pastille ronde avec icône (`.badge`) et bouton pilule (`.pill`).
- Grande date « 26 / Décembre / 2026 » dans le bloc d'en-tête, avec compte à rebours (JS : cible le 26/12/2026 à 11:00).

## Structure de la page (dans l'ordre)
1. `#top` : **première page plein écran** (100svh) : la photo du couple (`assets/couple.jpg`, recadrée 520 × 495 px) en fond, dégradé vers le bordeaux, « Nous nous marions », noms, date, flèche qui rebondit vers le bas. La photo doit rester la première chose vue (demande de l'utilisateur).
1a. `#poeme` (bordeaux) : section « poésie » juste avant la date : une bague, le titre « Deux cœurs, une promesse » et un court poème original en français. Les alliances sont une image détourée (PNG transparent) : `assets/bague.png` (`img.ringimg`).
1b. `#date` (bordeaux) : grande date « 26 / Décembre / 2026 » et compte à rebours.
2. `#infos` (crème) : lieu de la cérémonie, bouton « Voir sur la carte » (Google Maps).
3. `#annonce` (bordeaux) : faire-part, noms des mariés, familles.
4. `#details` (crème) : contribution avant le 5 décembre, contacts (`tel:`), ancre `#contact`.
5. `#rsvp` (crème) : fiche de l'invité. Le bouton ouvre WhatsApp (`wa.me/243842884066`) avec un message pré-rempli. Pas de serveur.
6. Pied de page bordeaux avec les noms.

## Navigation en bas (dock luxe noir et or)
- Barre sombre arrondie (`nav.bar#bar`), 5 icônes fines, séparées par de petits traits : **Accueil** (icône grille `#i-grid`), **Lieu**, **Faire-part**, **Contact**, **Présence** (même ordre que la page). Icônes SVG uniquement, **pas d'emojis**. Plus de bouton central ni de menu crayon.
- **Anneau doré métallique** (`.rg` / `.rgi`) autour de l'icône active. Il **glisse en douceur** d'une icône à l'autre selon la section visible (suivi du défilement dans le JS : `upd()`, `setActive()`, variable CSS `--i`). Un tap sur une icône y envoie directement.
- L'anneau tourne lentement (`@property --a`, animation `rot`).

## Mouvements au défilement
- Apparition des blocs (`.rv` / `.in`) : montée de 38 px et fondu, 1,3 s, courbe `cubic-bezier(.22,1,.36,1)`, **échelonnée** (`--rd`) quand plusieurs éléments arrivent ensemble.
- **Effet de profondeur sur la photo d'accueil** (`.hero img` bouge plus lentement, léger zoom) et le texte d'accueil remonte en s'estompant. Désactivé si `prefers-reduced-motion`.

## Règles de travail demandées par l'utilisateur
- Après **chaque modification**, fournir les fichiers à jour (`index.html` + `assets/`) et ce README.
- Les images vont dans les **assets** (pas incorporées en base64).
- Boutons du menu = icônes SVG, jamais des emojis.

## À faire / idées
- Ajouter des images décoratives (fleurs, soie, alliances) quand l'utilisateur les enverra, dans `assets/`.
- Programme horaire et dress code : informations non fournies, donc non inventées.
- Vérifier le deuxième numéro de téléphone.

## Rideaux et animations (demande : un site moins « plat »)
- **Écran d'ouverture (première chose vue)** : fond bordeaux. En haut, « Yoshua & Marie » en doré s'écrit de gauche à droite (révélation `clip-path`, une seule fois, puis léger halo lumineux et flottement très lent). Au centre, une **enveloppe d'invitation bordeaux avec liseré et feuillages dorés et cachet de cire** (dessinée en SVG, brindille `#sp`, bouton `#open` classe `.ev`). Au clic : le cachet disparaît, le rabat s'ouvre en 3D, la lettre (« Vous êtes invités · Yoshua & Marie · 26 · 12 · 2026 ») monte, puis l'écran `#cur` s'efface en fondu (`.open` puis `.gone`) et révèle le site. Le défilement est bloqué (`html.lock`) jusqu'à l'ouverture. Sans JS, `#cur` est masqué (`<noscript>`). Les anciens rideaux d'ouverture ont été retirés. L'enveloppe est inspirée de l'image envoyée par l'utilisateur (enveloppe bordeaux fermée + ouverte).
- **Photo du couple** : `assets/couple.jpg` agrandie à 1040 × 990 px et renforcée en netteté. La source étant petite, pour un vrai gain il faut une photo originale en haute résolution.
- **Rideaux entre les sections** : drapé bordeaux à plis et festons, avec liseré et pompons dorés (symbole `#drape`, classes `.s1` bordeaux vers crème, `.s2` retourné pour crème vers bordeaux). Les fleurs ont été **supprimées** (jugées peu belles).
- **Couleurs qui passent** : fonds bordeaux (`.w`) et crème (`.c`) en dégradé animé (`@keyframes flow`), grande date « 26 » en or scintillant.
- **Apparition au défilement** : chaque bloc de section se révèle (`.rv` / `.in`, `IntersectionObserver` dans le JS). Si le JS ne tourne pas, tout reste visible.
- **Paillettes dorées** qui montent sur la photo d'accueil (éléments `.sp` créés en JS).
- `prefers-reduced-motion` désactive les animations.

## Design premium (dernière couche CSS, à la fin du `<style>`)
- Palette : bordeaux profond, ivoire, or métallique (dégradés). Titres de section en Cormorant Garamond espacés, dorés sur fond bordeaux. Séparateurs `.dv` en filet doré dégradé, pastilles `.badge` cerclées d'or.
- Boutons `.pill` : or métallique avec reflet qui passe (animation `shn`) ; sur fond crème : bordeaux avec liseré or. Cartes `.fam`, `.count` en verre doré. Formulaire `.f` en carte ivoire, champs arrondis avec focus doré.
- Dock du bas aux couleurs du site (bordeaux, liseré or, anneau doré).

- Fiche de l'invité : volontairement minimale (nom, présence, nombre de personnes). Le choix « Contribution financière » a été retiré à la demande de l'utilisateur (mauvaise image) ; pas de noms d'accompagnants ni de préférence de repas.

## Images ajoutées
- `assets/bague.png` : alliances dorées détourées (fond blanc retiré), section poème.
- `assets/couple-or.png` : silhouette dorée du couple (fond noir retiré), dans le pied de page au-dessus de « Yoshua & Marie » (`img.cpl`).

## Ajouts du 29/11/2026
- **Icône d'onglet** : `favicon.svg`, `favicon.png`, `apple-touch-icon.png` (monogramme « Y&M » doré sur bordeaux), liées dans le `<head>`.
- **Aperçu WhatsApp** : balises `og:*` et `twitter:card` dans le `<head>`, image `assets/apercu.jpg`. **À FAIRE après la mise en ligne sur Netlify** : remplacer `https://REMPLACER-PAR-VOTRE-ADRESSE.netlify.app` (dans `og:image`) par l'adresse définitive du site. Les liens déjà partagés peuvent garder l'ancien aperçu en cache chez WhatsApp.
- **Programme et tenue** (section `#details`, au-dessus de « Contribution ») : tenue **blanc et orange** demandée par l'utilisateur, avec deux pastilles de couleur. Le **programme est improvisé** (seule l'heure de 11h est connue) : les horaires 13h, 14h, 16h et 17h sont à faire confirmer par le marié puis à modifier dans la liste `.prg`.
- Hébergement choisi : Netlify (glisser-déposer le dossier).

## Nouvelle invitation d'ouverture (remplace l'enveloppe, 29/11/2026)
- L'utilisateur trouvait l'enveloppe « trop basique » : l'**invitation occupe maintenant toute la première page** (`#cur`, plein écran, papier ivoire avec grain, double filet doré, ornements dorés aux quatre coins).
- Contenu : « Nous nous marions », **Yoshua & Marie** (écriture manuscrite bordeaux, qui s'écrit au chargement), « vous invitent à célébrer leur union », date « samedi 26 décembre 2026 », église CEP Najoth Rama, Camp Six, à partir de 11h.
- **Le sceau de cire « Y&M »** en bas (`#open`, classe `.wseal`) est l'élément à toucher : il se brise, puis l'invitation s'ouvre en **deux battants** qui glissent de chaque côté et laissent voir le site. Texte d'aide : « Touchez le sceau pour ouvrir ».
- Technique : la carte (`.cd`) est écrite une fois dans `.door.dl`, puis copiée par le JS dans `.door.dr` (chaque battant montre une moitié de la carte). Le défilement est bloqué (`html.lock`) jusqu'à l'ouverture.
- Correction : avec « réduire les animations » activé, l'invitation est masquée et le défilement n'est plus bloqué (avant, la page pouvait rester figée).
- Les anciens styles de l'enveloppe (`.ev`, `.eb`, `.lt`…) restent dans le CSS mais ne servent plus.
- L'utilisateur veut un **aperçu (capture d'écran) à chaque modification**.

## Compatibilité iPhone 6 / anciens iPhone (29/11/2026)
- L'utilisateur utilise un **iPhone 6 (iOS 12 au maximum)**. Le site doit rester compatible avec ce Safari ancien. À éviter ou à doubler d'un repli : `inset:` (écrire top/right/bottom/left), unités `svh`/`dvh` (toujours mettre d'abord une version en `vh`), `gap` sur un conteneur `flex` (utiliser des marges), `aspect-ratio`, `clip-path` sans `-webkit-`, `<use href>` sans `xlink:href`.
- Cause de la lumière blanche qui ne passait pas sur les boutons : `.pill:after` utilisait `inset:0`. Corrigé.
- **Invitation d'ouverture** : le défilement et le geste « tirer vers le bas » sont bloqués (`touchmove` annulé sur `#cur`), donc la barre du navigateur ne bouge plus. Elle est débloquée à l'ouverture.
- **Contacts** : les trois numéros sont dans `.cts`, boutons `.pill.ct` de même largeur, alignés au centre.
- **Chargement plus rapide** : `couple.jpg` 256 → 140 Ko (progressif), `couple-or.png` 355 → 39 Ko, `bague.png` 233 → 23 Ko ; la photo d'accueil est préchargée (`rel="preload"`) pendant que l'invitation est affichée ; les polices Google ne bloquent plus l'affichage.
- Sécurité : si `IntersectionObserver` n'existe pas, les sections restent visibles.
- Hébergement : l'utilisateur préfère **GitHub Pages** à Netlify (Netlify affichait « Powered by Netlify »). Adresse de l'aperçu WhatsApp à mettre à jour dans `og:image` une fois l'adresse GitHub connue (format : `https://NOM.github.io/DEPOT/assets/apercu.jpg`).
