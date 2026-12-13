# DA TPRacing / vocabulaire graphique maison

Document de travail de la routine d'amélioration continue. Créé le 08/08/2026 sur demande de
Thomas : la DA du site doit être PROPRE à TPRacing et se construire de façon cumulative,
jamais retomber dans un rendu générique « IA ». Ce fichier tient le vocabulaire validé, les
interdits et leur pourquoi. Il se LIT avant tout chantier de design ou de veille, et il
s'ENRICHIT à chaque journée qui touche au design (une entrée datée, sourcée, avec la capture
ou le retour de Thomas qui la justifie). Il n'est pas une deuxième charte : la charte PDF
(28 pages) reste la loi, ce fichier note comment elle se joue SUR LE WEB.

## 1. Fondations (charte, non négociable)

- Couleurs : marine #1E2635 DOMINANT, or #D49726 en ACCENT, blanc cassé #F6F7FC,
  rouge #C13221, vert #3E836E en micro-accent, qui signe l'HÉRITAGE et rien d'autre : sur l'accueil le titre
  « se transmet », la bande verte du diptyque et le mot « vert » de la bande origines ; sur pilote.html, « en 1987 »
  du titre des origines (classe `.v` sur les deux pages ; réécrit le 24/10, la ligne disait encore « seul endroit
  visible : la bande origines », faux depuis la v3).
  Jamais de tout-doré (retour Thomas sur le favicon, mémoire du 17/07).
- Petit texte sur fond clair (moins de 24 px, ou 18,7 px en gras) : une couleur de la charte qui n'atteint
  pas 4,5:1 descend d'un cran DANS SA TEINTE, jamais vers une autre couleur, et seulement pour ce texte-là.
  En place (audit a11y du 11/10) : vert #3A7C68 (4,6:1) pour le mot « vert » de la bande origines, or foncé
  #8F661A (4,8:1) pour les chiffres de la fidélité. L'or charte sur fond clair reste la question ouverte du
  15/07 à Thomas. Et pas d'atténuation par `opacity` sur un label posé sur un aplat : la hiérarchie se fait
  par la typo (opacité .8 = marine à 4,2:1 sur l'or, corrigé le 11/10).
- Sens des couleurs (p. 25 de la charte, repris par la bande origines) : l'or de Senna,
  le marine de la rigueur, le rouge de la persévérance, le vert des racines Papone.
- Typos : Korataki 700 pour les titres (police TRÈS large : environ 1,21 em par capitale,
  une demi-colonne tient environ 13 caractères par ligne, tout titre vise 2 lignes maximum,
  sinon on REFORMULE, accord de principe de Thomas du 18/07) ; Bebas Neue Pro pour les
  labels et kickers, **en coupe BOLD et seulement elle** depuis le 09/08 (voir le journal de DA) ;
  Inter pour le texte courant.
- Logo : COULEUR sur fond clair, BLANC sur fond sombre, jamais l'inverse. Le logo couleur
  dégradé est la version préférée de Thomas pour le numérique.
- Nom officiel au tiret court : « TPRacing - Thomas Papone Racing ». Aucun cadratin,
  aucun point médian décoratif : la ponctuation graphique maison = pastille damier + slashes.
- Numéro : le 47, seul numéro mis en avant. Les numéros des photos d'archives (324, 19, 20)
  sont des dossards de course, jamais des éléments de marque. Durci le 23/09 : ils ne passent
  pas non plus dans le TEXTE qui décrit l'image (alt, légende, title). La photo les montre, le
  texte ne les nomme pas. L'alt du hero du 22/09 disait « kart numéro 19 » et « numéro 20 » :
  un moteur et un lecteur d'écran lisent l'alt comme une affirmation, pas comme un décor.

## 2. Vocabulaire maison (validé, en production sur le site)

Chaque élément nouveau doit pouvoir se DIRE avec ces mots-là. Si l'idée a besoin d'un
langage étranger, elle ne passe pas.

- Damier : pastille damier des kickers, marquee incliné, collage damier duotone de la
  bande origines (grille cisaillée k=-0.32), liseré damier. **Deux recettes, et c'est le
  FOND qui décide laquelle** (mesuré le 18/08) : `or sur transparent` pour tout ce qui se
  pose sur du sombre ou sur une photo (pastilles, marquee, liseré du hero) ; `marine + or
  opaque` pour ce qui se pose sur du clair (tête de la ligne de course, liseré des cartes
  blanches). Transposer la première sur du blanc donne un ruban jaune pâle qui lit « taxi ».
  **Géométrie invariable** : la tuile du `repeating-conic-gradient` vaut le DOUBLE de la
  cellule, donc un liseré de 6 px = `background-size: 6px 6px` = deux rangées de 3 px. Et
  sous 4 px de haut le damier cesse d'être un damier : il ne reste qu'une rangée, qui lit
  comme une bordure `dashed`, soit un gabarit échangé contre un autre.
- Carrés biseautés : boutons et tuiles à coin coupé (clip-path ; attention, le clip rogne
  outline et ombres, anneaux de focus en inset).
- Brackets d'angle or : les coins de cadres photo de la galerie. **Une case de grille qui
  n'est pas une photo prend les MÊMES brackets** (12/08 : la tuile « Plus d'images » de la
  galerie était la seule case sans, elle lisait comme une plaque rapportée au milieu de
  huit photos cadrées). Reprendre le vocabulaire, c'est reprendre la règle CSS existante
  (`class="frame"`), pas en redessiner une variante.
- Coupes diagonales : pente UNIFIÉE 2.3vw (le 1,3 degré du marquee) pour toutes les
  bascules de section. **Et l'arête PORTE le damier** (06/09) : un filet or sur transparent
  de 10 px tourné sur la pente, même recette que les bandes de fin de hero. Une bascule de
  section n'est jamais une pente nue : là où le sol change, le drapeau passe.
- **Liseré damier en tête de carte claire : il vaut pour TOUTES les cartes de contenu du
  site, pas pour la page où on l'a posé** (22/09). Posé le 18/08 sur les 6 cartes de
  l'accueil, il avait laissé les 3 cartes de contact.html avec leur barre or pleine pendant
  cinq semaines : le site a donc porté deux signatures de carte blanche selon la page, dont
  la plus générique qui existe. Une pièce de vocabulaire se pose par FAMILLE d'objets, jamais
  par page, et sa règle CSS vit dans la feuille commune dès qu'au moins deux pages la portent
  (le `<style>` d'une page est le bon endroit pour ce qui n'existe que là, et seulement pour
  ça). Corollaire de contrôle : après avoir corrigé un objet, chercher ses FRÈRES ailleurs
  dans le site avant de refermer le chantier.
- **La ligne d'action d'une rangée de cartes s'aligne, et elle s'aligne par une mécanique,
  pas par la longueur des textes** (22/09, la règle du 19/08 enfin appliquée). Trois cartes
  côte à côte dont les boutons sont à trois hauteurs différentes se lisent comme trois blocs
  bricolés ; égaliser en raccourcissant les paragraphes ne tient à aucune autre largeur. Le
  geste juste est `grid-template-rows: subgrid` : les cartes partagent les rangées du parent,
  la rangée du texte prend la hauteur du plus long, les actions se posent sur une ligne à
  toutes les largeurs. Une carte à qui il manque le dernier élément laisse sa rangée vide, et
  c'est le bon échange : un vide en pied de carte se lit, un bouton désaligné se voit.
- Filet de fin de ligne : le `.filet` en `flex: 1` de `.signature-charte` (pied de page)
  se remonte au niveau d'un EN-TÊTE DE SECTION, en or de 2 px qui s'éteint vers la droite.
  Il tient le vide laissé à droite d'un titre fer à gauche, et il ne s'affiche en fin de
  ligne que s'il atteint une longueur prise dans la section elle-même (13/09 : la largeur
  d'une tuile de la bande partenaires, 196 px) ; en dessous il passe sous le titre, sur
  toute la largeur. C'est la règle du 10/08 appliquée : le filet accompagne le mot des deux
  côtés quand le bloc est centré, à droite seulement quand il est fer à gauche.
  **Une seule section le porte** : posé partout il redeviendrait un gabarit (leçon du 09/08).
- Mots géants Korataki en outline derrière les sections (Héritage, En piste, 47, Presse),
  et UN SEUL mot rempli d'or au scroll par page (règle du 03/08 : le principe charte
  « plein contre contour » animé, avec parcimonie).
  ⚠️ État au 02/11 : la refonte v3 validée par Thomas (23/09) les a tous retirés, la classe
  `.mot-geant` reste dans styles.css sans être posée. Ingrédient EN RÉSERVE : le remettre est
  une décision à soumettre à Thomas, pas une finition.
- Chiffres outline or (bande de chiffres, 404 géant).
- Fiche technique (20/10) : une STATISTIQUE se pose en `<dl>` à trois niveaux, libellé or Bebas à mini-damier
  (12 px, cases de 3 px entières), chiffre Bebas blanc, précision Inter grise ; filets fins entre colonnes, et sur
  téléphone lignes de chronométrage, chiffre calé à droite. Le chiffre GÉANT reste réservé au numéro d'identité (47).
- Légende en lisière (17/11) : une photo qui a besoin d'être NOMMÉE (année, discipline) porte sa légende sur son bord
  gauche, verticale, lue de bas en haut comme l'impression du bord d'un négatif : Bebas Bold .8rem marine, interlettrage
  .16em, « année / discipline », puis un filet or de 2 px qui monte et s'éteint. Ni sous la photo (registre presse), ni
  dessus (on salit l'image). Posée sur les photos héritage de pilote.html ; pas de crédit photo dedans (règle charte).
  RÈGLE DURCIE (21/11) : la légende ne pilote JAMAIS la hauteur de la photo. Elle porte `contain: inline-size` (en
  écriture verticale l'axe « inline » est la hauteur) et prend la hauteur de l'image, son filet se raccourcit (min 12 px).
  Sans ça, « 1988 / Formule Ford » (164 px) étirait la photo de 6 à 12 %. Une légende plus longue que la photo n'est
  pas posable : raccourcir le texte, pas la photo.
- Grain argentique global (SVG feTurbulence) + pointillés carbone sur les sections marine.
- Photos : VRAIES photos de Thomas et de la famille, en NOUVEAUX fichiers, originaux jamais
  modifiés. **Et depuis le 22/09, un ÉTALONNAGE MAISON commun aux photos de reportage**
  (recette complète au journal de DA du 22/09) : point noir et point blanc ramenés à une
  cible commune avec un gain bridé à 1,35, courbe en S douce, ombres tirées de 8,5 % vers le
  marine de la charte, verts d'herbe désaturés de 34 %, vibrance réservée aux tons moyens et
  hauts. Le régime ne change pas (ce n'est pas un duotone, le kart garde ses couleurs) :
  l'étalonnage fait FAMILLE là où dix photos de dix journées différentes ne se ressemblaient
  pas. La photo la plus éloignée de la famille se repère à la MESURE, pas à l'œil : sur le
  site, `galerie-pluie` sortait à 9,1 % de saturation contre 23 pour ses voisines et n'avait
  aucun noir (5e centile à 40/255), elle lisait délavée sans que personne ne l'ait remarqué
  en deux mois. **Deux régimes, à ne pas confondre** (précisé le 10/08 après mesure) : les photos
  de REPORTAGE publiées dans les grilles de contenu (galerie, cartes disciplines, partenaires
  en piste) restent quasi naturelles, la couleur du kart et de la piste est de la matière ;
  le duotone split-tone marine/or (+ grain + vignette) est réservé aux MONTAGES DE MARQUE
  (teaser pilote, cartes Open Graph, collage de la bande origines). Les photos héritage
  (Le Mans 1980, Patrice 1987/1988) sont publiées BRUTES : la matière d'époque est la matière.
- Signe de liste = **carré biseauté or de 9 px**, jamais la puce ronde du navigateur
  (posé le 11/08 ; l'entrée précédente annonçait ici des « chevrons de vitesse » qui
  n'ont jamais existé sur le site, voir le journal du 11/08). La géométrie est celle de
  TOUS les biseaux maison : les DEUX coins coupés, haut-droit et bas-gauche.
- Ponctuation graphique : pastille damier et slash. Jamais de tiret décoratif, jamais de
  point médian.
- Label TPRacing = **Bebas BOLD + interlettrage large**, jamais l'inverse. Les deux vont
  ensemble : le tracing large seul donne le label fin et distingué des présentations
  génériques, la graisse seule perd la respiration de la charte. Ratio de référence,
  repris du dossier sponsoring : quand on passe en Bold, on resserre l'interlettrage
  d'environ 12 % (2,8 au lieu de 3,2) pour que la ligne reste tenue.
- Un élément volontairement TROP GRAND par écran : c'est ce qui fait poster plutôt que
  template (consigne du 10/07).
- **Le vide est de la matière, et il se mesure.** Deux blocs de nature différente ne se
  touchent jamais : entre eux, le pas vertical de la section qui les porte (66 px sur
  l'accueil, le même que la marge d'ouverture de `.trust`). Un intervalle inventé au jugé
  se voit autant qu'un intervalle nul (entrée du 10/08).
- **Un point de rupture est une mesure, et rien ne se cache sans destination de repli**
  (règle du 08/09). La largeur à laquelle un élément disparaît se calcule sur la place qu'il occupe
  et sur l'espacement que le bloc déclare lui-même, jamais sur un palier rond repris du voisin :
  la nav supprimait deux liens à 820 px alors qu'ils tenaient jusqu'à 600, laissant 227 px de vide
  dans la barre. Et comme le site n'a AUCUN panneau de menu, ce qu'on retire du haut doit se
  retrouver au pied : avant tout `display: none` responsive sur un lien, vérifier au `grep` que sa
  cible garde au moins un lien entrant à cette largeur-là. Vu chez Caterham, Birel ART et CRG, qui
  escamotent mais ne suppriment jamais.
- **Le diptyque des générations** (22/09, hero de l'accueil, validé par Thomas sur maquette
  Figma) : Patrice en 1987 et Thomas en 2020, DE FACE, dans le même cadrage, détourés et posés
  sur le marine, à la même hauteur, les deux karts se touchant au centre. C'est la seule
  symétrie autorisée du site, parce qu'elle a un sens : deux générations, un même geste. Les
  légendes se font face dans le vide entre les deux casques. Sur téléphone il devient une
  frise verticale, 1987 en haut, 2020 en bas, séparés par un liseré damier. **Aucune autre
  marque ne peut poser cette image**, c'est ce qui la rend TPRacing et pas « racing ».
- Emblème TP : dans l'intro (il atterrit désormais sur le logo de la nav), en contour géant filigrane dans les fonds de section, en petit
  format or au bout du filet de la signature de bas de page. **Une seule occurrence du monogramme
  par coup d'œil** (règle du 04/09) : quand la marque se répète dans le même écran, elle ne signe
  plus, elle se redouble. La signature de charte se pose donc là où le logo n'est pas, et
  l'intervalle qui les sépare est le pas vertical du bloc, jamais un reste de mise en page.
- Mouvement : sobre et lié à la course (intro tracé de circuit, ligne de course de
  progression, marquee asservi au scroll, reveals) ; tout est coupé en
  prefers-reduced-motion ; jamais d'effet « waouh » sans rapport avec la piste.
  **Le survol RÉCOMPENSE, il n'INFORME pas** (règle du 16/08) : il peut agrandir une
  photo ou filer un liseré, jamais porter seul un fait. Une donnée factuelle est
  écrite en permanence, sur toutes les largeurs — et si un état transitoire devient
  permanent, son contraste se REMESURE, il n'a pas été calibré pour être lu.
  **Et il ne COMMANDE pas non plus** (règle durcie le 06/09) : un écran tactile rapporte
  `pointer: coarse` et `hover: none`, donc toute règle `:hover` y est morte, et le
  `:focus-within` d'appoint suppose d'y poser le focus, ce qui sur un lien veut dire
  partir. Ce qui BOUGE tout seul porte donc une commande VISIBLE, dessinée dans le
  vocabulaire maison. La bande partenaires a vécu sept semaines sans arrêt possible
  sur téléphone parce que ses deux pauses étaient des états de pointeur.
  **Mais avant de dessiner cette commande, demander si le mouvement automatique est
  seulement VOULU** (règle ajoutée le 12/09) : le bandeau se disait « asservi à la
  vitesse de scroll » et portait pourtant une dérive constante de 0,65 px/frame, qui
  était tout ce qu'il y avait à arrêter. Retirée, il ne bouge plus que de ce que le
  lecteur bouge — donc plus rien à commander, aucun mobilier ajouté, et la promesse
  du code devient vraie. **Un mouvement lié au geste du lecteur vaut toujours mieux
  qu'un mouvement autonome muni d'un bouton** : il ajoute du sens là où l'autre ajoute
  une pièce. Ordre de préférence, désormais : (1) lier le mouvement au lecteur,
  (2) le supprimer, (3) lui donner une commande visible.

- **Trois niveaux de texte, pas deux** (veille du 12/11, Leclerc regardé en 1280 et 390) : titre Korataki ; puis le
  CHAPEAU (`.lead`), Inter environ 1,28 fois le corps, interligne 1,55, lignes équilibrées (`text-wrap: balance`), au plus
  45 signes, et en couleur de la CHARTE (marine sur clair, blanc cassé sur sombre) ; puis le texte courant, Inter 16 px,
  interligne 1,75, en gris, au plus 75 signes par ligne. Un seul chapeau par section, toujours juste sous le titre. Un
  chapeau qui a la taille et la couleur du texte courant n'est pas un chapeau : c'est le signal « tout à la même échelle ».

## 3. Interdits (chaque ligne vient d'un rejet réel de Thomas)

- **Les traces de pneus larges et grainées** (« ça fait trace de tracteur », 08/10) puis **la pluie
  de lignes de vitesse** (29 traits, « trop Star Wars, guerre des étoiles, il y en a trop », 08/10).
  Leçon tirée des génériques officiels regardés image par image le jour même (F1 2026, logo F1 2018,
  WEC) : **la vitesse se dit par le SUJET en mouvement (le logo filé, surexposé, qui freine), jamais
  par un décor de traits autour de lui.** Les traînées n'y vivent qu'une demi-seconde, puis le logo
  reste seul, net, sur un fond nuit. Dans une composition fixe, 3 traits au maximum.
- Plaques rectangulaires plates sur fond vide, layout symétrique sage, zéro texture :
  « trop fade, ça fait Claude » (10/07, v1 des overlays ; v1 et v2 du site rejetées pour
  la même raison). Remède : matière (grain, duotone, photo), asymétrie, oversize.
- Rendu « template IA » : dégradés violet/bleu génériques, glassmorphism, cartes toutes
  identiques, rangées d'icônes rondes, tout à la même échelle. Hors charte et hors sujet
  (reality-check StudioMeyer consigné le 03/08). **La barre d'accent pleine en tête d'une
  carte blanche en fait partie** (18/08) : c'est la carte par défaut de toutes les
  bibliothèques de composants, et sur ce site c'était le seul endroit où l'or servait
  d'APLAT sur du clair. L'or est un trait, un contour, un texte ou un damier ; quand il
  devient une surface, il n'accentue plus, il remplit.

- Un signe de DA que Safari et iOS ne rendent pas n'est PAS un signe de DA (18/08, à propos
  de `corner-shape: bevel` : Chrome et Edge seuls, Firefox et Safari à zéro). Un enrichissement
  peut être réservé à un moteur ; une pièce de vocabulaire, non, sinon la marque a deux
  visages selon le téléphone. Se tranche sur les données de compatibilité, jamais sur un billet
  de blog.
- Le tout-doré (rejet du favicon doré, 17/07) : l'or est un accent, le marine domine.
- **Le surtitre qui redit le titre** : rejeté par Thomas le 09/08, « la plupart des surtitres font
  trop robotiques car pas très utiles », exemple donné « Ils nous soutiennent » au-dessus de
  « Ils nous font confiance ». Une étiquette de rubrique (« Qui sommes nous », « Contact »,
  « Dans les médias », « Informations légales ») est collable sur n'importe quel site : c'est la
  signature du gabarit. **Règle : un surtitre ne se pose que s'il porte une information que le
  titre ne PEUT pas porter, s'il est le seul mot d'arrivée d'une ancre réellement cliquée dans le
  site, ou s'il est le seul en-tête d'un bloc sans titre.** Dans tous les autres cas la section
  s'ouvre sur son titre, et c'est la matière graphique qui l'installe (mot géant, logo, emblème
  filigrane, cadres à brackets), pas un label.
- **La typo trop FINE** : les labels en Bebas Middle ont été rejetés par Thomas le 08/08,
  « ça fait présentation Claude IA ». Un trait maigre en capitales espacées, c'est le
  registre du slide d'entreprise, pas celui de la course. Le sport auto écrit épais.
  Remède appliqué le 09/08 : coupe Bold seule (aucune Middle chargée, donc aucun recoin
  du site ne peut retomber dans le fin), interlettrage large conservé.
- Le trop-plein : la page jeu.html a été RETIRÉE le 25/07 (« ça en fait trop, laisse
  juste sur la page 404 »). Pas de nouvelle page ni rubrique sans accord, enrichir
  l'existant, sobriété d'abord.
- Carton de fin chargé (emblème + texte + damier) rejeté le 10/07 : pour les éléments de
  marque, viser le logo sting studio (logo seul, résolution rapide, zéro texte superflu).
- Compteurs ou blocs VIDES en attendant du contenu : contre-exemple hrtdriver.com
  (« Results » à 0 partout), consigné le 03/08. On ne crée rien de creux.
- Amplitudes excessives : la dérive de bandes photos à plus ou moins 130 px jugée « trop »
  (plus ou moins 45 px validé). Le mouvement TPRacing est tendu, pas flottant.
- Pas de crédit photo, sauf la mention « © Thierry Chomel et photographes officiels de
  ligue » déjà en place.

## 4. Le test des 4 questions (avant d'accepter une idée de design ou de veille)

1. Est-ce que ça parle du sport auto ET de TPRacing en particulier, ou est-ce que ça
   pourrait être collé sur n'importe quel site ?
2. Est-ce que ça se dit avec le vocabulaire du chapitre 2 ?
3. Est-ce que le ratio marine dominant / or accent est respecté ?
4. Est-ce que ça ajoute de la MATIÈRE, ou seulement un effet ?

Les quatre doivent passer. Sinon : écarté, et on note pourquoi au backlog (les refus
motivés valent autant que les idées retenues, ils empêchent de re-proposer).

## 5. Journal de DA (une entrée par jour qui touche au design, avec sources)

- **06/12, tant que la barre tient, rien ne se replie** (veille LE MENU SUR TÉLÉPHONE, captures 390 menus ouverts de
  mclaren.com/racing, astonmartinf1.com/en-GB, manthey-racing.de/en, tonykart.com) : les quatre ouvrent le même tiroir,
  une liste en police de texte sur fond plein ou flouté, la moitié de l'écran vide, et l'appel à l'action caché derrière
  les trois traits. Règle maison qui en sort : la navigation de TPRacing reste une plaque biseautée où tout se voit (logo,
  liens en Bebas, bloc or « Devenir partenaire »), et un menu repliable n'existe que si les destinations ne tiennent plus.
  Si ce jour vient, le tiroir parle la langue maison (fond marine à grain, liens en Korataki, coin biseauté, bloc or
  conservé) et JAMAIS la liste nue ni la photo floutée (glassmorphism). Ce que McLaren confirme : le coin coupé
  (`clip-path` à un biseau de 18 px) est un code partagé du sport auto, le nôtre est à sa place. Captures :
  menu/K_mclaren.jpg, S_aston.jpg, K_manthey.jpg, TP_nav.png du scratchpad du 05/12.

- **01/12, une série de photos se lit comme un damier** (veille LA GALERIE, captures 1280 et 390 de
  akkodis-asp-team.com/fr/medias-photos-et-videos.php, williamsf1.com « In Photos » Qatar, magnumphotos.com,
  pierregasly.com/collections/the-gallery) : quand plusieurs photos se côtoient, elles se posent bord à bord, SANS gouttière
  ni coin arrondi, et alternent avec un aplat de couleur ou une photo éteinte, ce qui dessine le damier de l'emblème (Akkodis
  le fait en éteignant la diagonale de chaque 2 x 2, nos chapitres pilote le font avec l'aplat or, blanc ou rouge). Interdit
  qui en sort : la grille de vignettes égales séparées par des gouttières blanches, c'est la galerie d'un CMS. Une série
  tient aussi par UN étalonnage commun (Williams : toute la série en nuit bleue) ; chez nous, le duotone. Captures :
  veille/planche_akkodis.jpg, planchem_akkodis.jpg, planche_williams.jpg, planchem_tp.jpg du scratchpad du 01/12.

- **27/11, le premier écran sur téléphone ne s'arrête pas sur un vide** (veille, 8 sites en 390) : chez Baltic, Manthey
  et Tony Kart le hero mobile est plus court que l'écran (Baltic le fixe à 571 px, `h-[571px] md:h-screen`) et la section
  suivante entre, titre lisible. Règle maison qui en sort : un premier écran mobile se ferme soit par la section suivante qui
  entre (accueil, contact), soit par une fermeture DESSINÉE (bande cinéma du pilote), jamais par une marge vide. Interdit
  confirmé chez Tony Kart : un titre blanc en ombre portée sur une photo non teintée devient illisible dès qu'un logo passe
  derrière. Captures : veille/zoom1.png, zoom2.png, nous844.png, nous667.png du scratchpad du 27/11.

- **26/11, « vous êtes ici » vaut pour toutes les pages** (audit de cohérence n°3) : le soulignement or de la nav
  signale la page courante sur pilote.html et contact.html ; sur l'accueil, dont les liens pointent vers des sections, il
  signale la SECTION lue (bande au milieu de l'écran, IntersectionObserver), et rien hors des sections nommées. Même
  trait, même règle `.active`. Corollaire : un libellé de navigation garde sa forme (label Bebas Bold) sur la page qu'il
  désigne, même quand il cesse d'être un lien (pied de mentions-legales.html). Captures : v-all.png, P-*.png du scratchpad.
- **25/11, texte au-dessus d'un montage** : une ligne posée au niveau des têtes tient dans l'espace ENTRE les silhouettes,
  en lignes équilibrées (`text-wrap: balance`), jamais dessus. Une scène en 100svh se règle aussi en HAUTEUR : la regarder
  à 600, 640 et 720 px de haut, pas seulement par largeurs. Un label sur plusieurs lignes a son propre interligne (1,3),
  et ne commence jamais une ligne par un slash.

- 2026-11-23 (veille LE CALENDRIER, captures de indycar.com/Schedule, fiaformulae.com/en/calendar, motogp.com/en/calendar) :
  **dans une rangée de circuits, le NOM du lieu est la donnée, le numéro de manche l'annonce.** Nom Bebas Bold .88rem blanc
  cassé, numéro .74rem or, tracé or au-dessus. Un tracé ne descend pas sous 75 px de case : en dessous la rangée passe de 6
  à 3 colonnes. Ni photo de lieu d'emprunt, ni compte à rebours.

- 2026-11-21 (audit RENDU À TOUTES LES LARGEURS, pas de veille) : la légende en lisière du 17/11 déformait la photo 1988
  qu'elle devait servir (rangée de grille étirée par la légende verticale, visage du pilote écrasé). Corrigé et règle
  durcie dans la section 2. Leçon de méthode : un nouvel ingrédient se vérifie aussi par l'audit des RATIOS d'images, pas
  seulement à l'œil, l'écart de 6 % ne se voyait pas sur la capture du jour de pose.

- 2026-11-17 (veille LA LÉGENDE PHOTO, captures 1280 et 390 de magnumphotos.com, hodinkee.com, the-race.com,
  formula1.com, goodwood.com/grr, petrolicious.com, motorsportmagazine.com, 24h-lemans.com, mclaren.com/racing/heritage) :
  **une légende de site de course n'est pas une phrase de magazine, c'est une étiquette.** VU : Magnum et Hodinkee
  légendent en phrase, sous la photo, gris, calée au bord gauche de l'image (registre éditorial) ; Le Mans en capitales
  condensées 14 px à 50 % de blanc, légende à gauche et crédit à droite sur la même ligne (`figcaption` en flex
  `justify-content: space-between`) ; Motor Sport pose le crédit À LA VERTICALE contre le bord droit de la photo
  (`position: absolute; right: 0; bottom: 0` + `transform: rotate(-90deg)`, 10,8 px italique gris) ; The Race,
  Goodwood, Petrolicious et McLaren ne légendent pas. Retenu : le geste vertical de Motor Sport, dit avec nos mots
  (Bebas Bold, slash, filet or) et réservé à ce qu'il faut nommer. Mécanisme maison : `writing-mode: vertical-rl` +
  `rotate(180deg)` dans une colonne de grille de la `figure`, ce qui laisse la légende hors de l'image et à sa hauteur
  exacte. ⚠️ `picture` est en `display: contents` sur le site : c'est l'`img` qu'on place dans la grille.

- 2026-11-15 (axe A, contact.html) : **une rangée de cartes égales dit « ces choses se valent » ; si elles ne se valent
  pas, la mise en page doit le dire.** Les 3 canaux de contact étaient 3 cartes identiques alors que l'email porte les
  dossiers. Règle : quand des éléments voisins ont un ORDRE, le premier prend la largeur et son contenu le plus concret
  (ici l'adresse elle-même) devient l'élément trop grand ; il garde la famille (liseré marine ouvert d'or) et reçoit les
  brackets `.frame` existants, pas une variante. Contre-épreuve vue à la capture : agrandir une carte en HAUTEUR sans
  contenu à y mettre crée du blanc plat ; on agrandit en LARGEUR, là où le texte et l'objet peuvent se faire face.

- 2026-11-12 (veille LE TEXTE COURANT, 6 sites regardés et mesurés, puis nos 5 pages) : **la hiérarchie se joue aussi
  sous le titre.** Charles Leclerc ouvre chaque chapitre par un chapeau 1,5 fois plus grand que le texte et à l'encre du
  titre ; McLaren Heritage, Leica et Rapha montrent l'inverse (colonne de 81 à 87 signes, ou sérif à 12 px) et lisent
  « page de blog ». Chez nous, `.lead` était le texte courant à 2 % près. Règle maison posée en section 2 : trois niveaux,
  le chapeau prend une couleur de la charte, le gris reste au texte courant. Écartés : papier millimétré (langage étranger),
  texte de graisse 100 (illisible en petit), filet coloré court sous les titres (gabarit corporate).

- 2026-11-06 (finition, page pilote sur Retina, crops à 100 % avant/après sur 6 photos) : **une photo retouchée ne se ré-étalonne
  pas, on lui rend son détail.** Sur le simulateur détouré et la photo de téléphone de 2015, refaire l'étalonnage depuis l'original
  changeait l'image (blancs brûlés, bruit dur, halos autour des cheveux). Garder les couleurs du fichier publié et n'y ajouter que le
  détail fin de l'original, à l'intérieur du sujet, garde la photo que Thomas a validée, en plus net. Règle maison : **une version de
  plus grande taille doit être la même image**, écart après réduction contrôlé et regardé, jamais une nouvelle interprétation.

- 2026-11-03 bis (audit qualité visuelle, tracés Academy mesurés à 5 positions de scroll et regardés avant/après) : **un
  dessin au scroll doit être FINI là où l'on s'arrête pour le lire**, c'est-à-dire avant que l'objet n'atteigne le milieu
  de l'écran. Une animation qui ne se termine qu'en haut d'écran laisse au lecteur un état intermédiaire, et pour un tracé
  de circuit cet état dit « circuit cassé ». Règle maison : les révélations au scroll se terminent à `cover 35%` (mur des
  partenaires, tracés Academy) ; seules les scènes épinglées (« Le volant se transmet ») ont le droit d'utiliser toute
  leur course.

- 2026-11-03 (finition, page pilote de 481 à 700 px, crops à 100 % avant/après et captures du rendu final) : **une
  photo ne s'agrandit jamais, une taille de plus se TIRE DE L'ORIGINAL, et c'est l'image publiée qui fait foi.** Le
  cadre se retrouve dans l'original (appariement SIFT, pas à l'œil), l'étalonnage s'apprend du publié vers l'original
  (LUT 3D) au lieu d'être rejoué, sinon la même photo n'aurait pas la même couleur selon la largeur d'écran. Ce qui a
  été retouché localement (le simulateur, détouré sur un bleu nuit uni) ne passe pas par une correction globale ni par
  un filtre guidé (halos clairs autour des cheveux, peau bleuie, vus sur capture) : il lui faut son masque. Gain visible
  à cette densité : lettrages des casques, gouttes d'eau, grain de peau ; nul sur une photo filée (FEED), qu'on garde
  pour la cohérence parce qu'elle ne coûte que 15 Ko.

- 2026-11-02 (veille LA REVUE DE PRESSE, captures 1280 et 390 de mory-sacko.com/presse, williamsf1.com/news,
  astonmartinf1.com/en-GB/news, charlesleclerc.com/en/news, isackhadjar.com/news) : **une liste de presse est une feuille
  de temps : chaque ligne porte sa date, la plus récente en tête.** Les cinq le font, de la colonne étroite d'Aston Martin
  aux petites capitales de Williams. Pas de photo d'article (elles appartiennent aux journaux), pas de numérotation tant
  que la liste est courte (le « ( 01 ) » de Sacko dit le volume, à 3 lignes il dirait le vide). Sur téléphone, une liste
  à colonnes s'EMPILE : Sacko garde ses 3 colonnes à 390 et coupe les noms de journaux en deux.

- 2026-10-24 (audit de cohérence, les 5 pages regardées en 1280 et 390, première fois depuis la v3) : **une famille
  d'objets se juge à sa FORME avant sa couleur.** Le bandeau de fin de contact.html avait la bonne matière (marine,
  pointillés carbone) et la bonne typo, et lisait pourtant comme la barre « Prêt à commencer ? » de n'importe quel
  gabarit, parce qu'il était le seul aplat marine du site à quatre angles droits, posé entre des boutons biseautés.
  Il prend le biseau du portique de la 404 : tout aplat sombre détaché du fond (plaque, bandeau, tuile) a ses deux
  coins coupés, haut-droit et bas-gauche, comme les boutons. Corollaire de contrôle, à chaque audit de cohérence :
  inventorier les `clip-path` et chercher l'objet de la famille qui n'en a pas. Deuxième règle, typographique : **deux
  familles sur une même ligne s'alignent sur la ligne de base**, jamais sur le haut des boîtes (la ligne légale du pied
  mêlait Inter et Bebas et décrochait de 4 px).

- 2026-10-18 (finition, mesures au pixel sur nos propres clôtures, avant/après) : **un filet posé sur une coupe
  `clip-path` vit SOUS la coupe, jamais à cheval.** Centré sur l'arête, le clip en mange la moitié et le reste dépend de
  l'arrondi : 1 px ici, 1,9 px là, pour le même objet. Il descend donc sous la coupe, avec 1 px enfoui pour que le bord
  anticrénelé tombe dans l'or (sinon un liseré gris de marine apparaît au-dessus), et il déborde de quelques pixels aux
  deux bouts, car un rectangle tourné ne touche plus les bords de l'écran. Un trait de la DA se juge à son épaisseur
  RENDUE, mesurée sur capture, pas à la valeur écrite dans la feuille.
- 2026-10-09 bis (veille LE PARCOURS, captures 1280 et 390 de charlesleclerc.com, isackhadjar.com,
  landonorris.com, pierregasly.com, georgerussell63.com) : **aucune zone sombre du site n'est un marine
  plat ; tout marine visible porte une trame, pointillés carbone ou grain `.grain` de la v3.** Vu chez Leclerc : les
  vides entre les photos décalées de son chapitre des débuts tiennent parce que le fond porte un
  quadrillage fin incliné ; chez Gasly et Russell, même quantité de vide sur un fond nu, et c'est
  exactement ce qui fait gabarit. Chez nous, les 5 cartes collantes de la frise (850vh au total) avaient
  échappé à la règle « pointillés carbone sur les sections marine » parce qu'elles ne sont pas des
  `.section-marine` mais des `.carte` à fond variable (`--c-fond`). Leçon de méthode : **une règle de
  matière se vérifie sur la COULEUR rendue, pas sur la classe** ; chercher tout fond marine ou nuit du
  site et s'assurer qu'il porte une trame, quelle que soit la classe qui le peint (sonde du jour : tout élément
  de plus de 60 % de large et d'un demi-écran de haut, fond de luminance < 70, sans `radial-gradient` 1 px ;
  restent seulement `#academy` et `#presse`, qui ont le grain en `::after`, et deux fonds recouverts). La recette ne se
  redessine pas (26 px, alpha .035, `radial-gradient(1px, transparent 1.5px)`), le quadrillage incliné de
  Leclerc n'est pas importé : c'est son vocabulaire, pas le nôtre.
- 2026-10-09 (intro, idée de Thomas) : **la lumière court SUR le logo et en suit le dessin.** Trois
  traînées entrent à gauche du T, traversent la barre et le damier, puis épousent le virage du P où
  elles se diluent : le logo devient un circuit (ligne droite des stands, puis virage), et le damier
  qu'elles franchissent s'allume derrière elles. Règle : une traînée posée sur un logo suit SES formes
  (relevées au pixel), jamais une trajectoire arbitraire qui le traverse.
- 2026-10-08 (intro et clôtures, demandes de Thomas « plus fin, style animations F1 », « utilise la
  suite Adobe », « joue plus avec le logo », « suis les codes et tendances de montage ») : **le logo est
  le sujet du mouvement, et son DAMIER devient les feux de départ.** Analyse faite en REGARDANT les
  vidéos officielles (images extraites toutes les 0,2 à 2,5 s, planches dans
  `Communication/Refonte design site/Intro depart (08-10)/Veille/`) :
  (1) F1 2026 (DissEmbargo) : ouverture sur le logo extrudé dont seules les ARÊTES émettent la lumière,
  la caméra fonce dedans et ses traits flous deviennent la transition ; fermeture inverse, une bande de
  lumière se résout en logo filé qui refroidit et se pose À PLAT sur un fond nuit, sans aucun effet, en
  1,5 s. (2) WEC : la voiture fonce, une gerbe de traits de 0,4 s, puis le logo arrive SUREXPOSÉ avec
  une traînée horizontale qui s'éteint en 0,6 s, et reste sur un fond où l'on devine des tracés de
  circuit très éteints. (3) Logo F1 2018 (W+K) : le logo projeté en lumière sur l'asphalte, la marque
  dans le décor de course. (4) F1 Academy 2026 : les traits de vitesse groupés en BLOCS parallèles,
  jamais éparpillés. (5) Formula E S12 : tunnel radial en ouverture seulement. Codes retenus : la
  vitesse est portée par le logo lui-même ; les traînées sont éphémères ; surexposition qui retombe ;
  une seule direction de déplacement ; arrivée en courbe exponentielle et pose franche ; image finale
  propre. **Traduction TPRacing (en ligne) :** l'emblème arrive filé (flou directionnel 120 et 320 px fait
  dans Photoshop) et surexposé, traînée or derrière l'élan or, il freine et refroidit ; puis **les
  5 rangées du damier de l'emblème s'allument une à une, 100 ms d'écart, comme les 5 feux d'un départ
  F1** (de bas en haut, donc de gauche à droite puisque le damier est en italique), l'emblème
  s'assombrit légèrement pour que la lumière ressorte, extinction d'un coup = départ, et il se pose sur
  le logo du menu. Aucun autre site ne peut faire ce geste : il n'existe que parce que l'emblème TP
  porte un damier de 5 rangées. Clôtures : 3 traits de lumière (la 47 en or + 2 blancs), traînée,
  halo, éclat anamorphique et grain faits dans Photoshop, composition posée et relue dans Illustrator.
  Écarté : la radiale « hyperespace » (Formula E, WEC) en continu, et toute ligne qui reste à l'écran
  autour du logo.
- 2026-10-06 (axe A, les clôtures) : **la trace de pneu signe aussi la FIN des pages, là où le texte parle
  d'« écrire la suite ».** Les deux sections qui ferment l'accueil et pilote.html étaient des plaques marine vides,
  l'une centrée-symétrique. Elles reprennent le fichier de l'intro (`intro-traces.svg`, la 47 en or) en moitié
  droite, entrée en fondu côté texte, balayée dans le sens de la course. Règles qui en sortent : (1) **une trace ne
  passe JAMAIS sous un texte, un bouton ou un lien** (contrôlé au pixel à 6 largeurs ; le soulignement or d'un lien
  posé sur une trace or s'y confond) ; (2) l'intro et les clôtures sont les DEUX seules places de la trace : elle
  ouvre la visite et elle la referme, l'ajouter ailleurs en ferait un motif de fond, l'interdit du damier « rare »
  vaut pour elle aussi ; (3) **la composition de clôture est asymétrique** : texte à gauche, matière à droite,
  jamais un bloc centré seul sur son aplat. Pourquoi c'est TPRacing : la phrase dit « écrire la suite », l'image
  montre une 47 qui vient de passer ; aucune autre marque ne peut poser ces traces-là.

- 2026-10-05 bis (veille « le partenaire ») : **un filet de grille appartient à la grille, pas à la case.** Le mur
  partenaires a perdu un filet à 1280 parce que chaque case, animée au défilement, passe sur son propre calque, et
  qu'à largeur fractionnaire le fond d'une case recouvre au pixel le filet de sa voisine. Règle : dans toute grille à
  filets dont les cases bougent, le FOND est porté par le conteneur et les cases restent transparentes ; contrôle au
  pixel à 1280 (la largeur la plus courante) en DPR 1 et 2, et en `prefers-reduced-motion` pour isoler l'animation.
  Pourquoi c'est TPRacing : le mur est la case de chaque partenaire, une case fondue dans sa voisine se voit comme une
  erreur de respect, pas comme un détail. Et une observation de veille, pas encore une règle : ART, Saintéloc, Visma
  et Malizia ramènent les logos de leurs partenaires à UNE encre (fichiers redessinés en gris ou blanc, jamais un
  filtre CSS) ; notre mur garde les couleurs d'origine par choix validé sur le prototype v3, question ouverte à Thomas.
  Captures : scratchpad de la session 7af3a317, `veille/shots/` (art, sainteloc_p, visma, malizia, manthey, tp, tp2).

- 2026-10-05 (veille « la page contact ») : **aucune page du site sans photo réelle, et la page qui parle aux
  partenaires montre leurs logos en course.** Vu chez Jota, United Autosports, Kart Republic et Caterham : la page
  contact d'une écurie s'ouvre sur la piste, jamais sur un aplat. Notre réponse ne reprend ni le duotone rouge en
  `multiply` de Jota ni la photo pleine de United : elle se dit avec le vocabulaire maison. **Le panneau photo
  effilé** : un rectangle photo fer à droite dont l'arête gauche part en biais (silhouette asymétrique, pas une
  plaque), et l'arête PORTE un liseré or de 3 px, comme les bascules de section portent le damier. En une colonne,
  le même panneau devient une bande dont l'arête haute prend la pente 2.3vw. Règles : (1) le panneau ne passe
  jamais sous la nav fixe, le sujet de la photo doit rester entier ; (2) le liseré est un TRAIT, jamais une bande
  d'or ; (3) sur fond marine, le montage est en duotone marine aux hautes lumières dorées (régime « montage de
  marque »), pas une photo de reportage en couleurs. Captures de référence : jota.png, united.png, kartrep.png,
  caterham.png du scratchpad du 05/10.

- 2026-09-30 ter : **aucun pictogramme en caractère Unicode.** Une flèche, un check, une étoile tapés comme du texte
  dépendent de la police du visiteur : quand Bebas ou Inter n'ont pas le glyphe, l'iPhone le prend dans sa police
  d'émojis et le site affiche un carré bleu étranger à la charte. Tout pictogramme est un SVG en `currentColor` ou
  en or, dessiné avec le vocabulaire maison. La flèche de sortie `.fl` en est le modèle : trait diagonal + équerre
  d'angle (le bracket or des cadres photo), bouts carrés, épaisseur calée sur les fûts de la Bebas Bold.

- 2026-09-30 bis (intro, demande de Thomas) : **la trace de pneu entre au vocabulaire maison.** Un filet lumineux
  est un signe générique (n'importe quelle marque tech en a un) ; une empreinte de gomme ne peut venir que d'une
  voiture qui a roulé. Règles : (1) la sculpture est RELEVÉE sur le vrai pneu de la voiture concernée, jamais un motif
  de pneu générique ; (2) les traces vont par paires (deux roues d'un même train), c'est ce qui dit « une voiture »
  et pas « une rayure » ; (3) l'or est réservé à la 47, les autres passages restent en blanc cassé faible, le marine
  domine ; (4) une trace a de la MATIÈRE (grain de gomme en amas, entrée et sortie en fondu), jamais un aplat net.
  Pourquoi c'est TPRacing : c'est le seul signe du site qui dit la course par sa preuve physique, et il porte le
  numéro du pilote par sa couleur.

- 2026-09-30 (axe B, bords d'images) : **un détourage se juge sur SON fond, jamais sur le damier gris de
  l'éditeur.** Le liseré clair autour de Thomas était invisible sur le blanc du prototype et saute aux yeux sur le
  marine du hero. Règle durcie : tout sujet détouré posé sur marine ou vert passe la mesure du liseré (pixels de bord
  plus clairs que le fond ET que le sujet, composés sur la vraie couleur de la section) avant publication, seuil
  pratique autour de 15 %. Le remède maison est la décontamination des couleurs de bord (la couleur du sujet repoussée
  dans ses pixels semi-transparents), jamais une érosion de l'alpha qui amaigrit la silhouette, ni un contour ou une
  ombre portée ajoutés pour cacher le défaut. Pourquoi c'est TPRacing : la DA repose sur des photos RÉELLES découpées
  et posées sur la couleur de la charte ; un liseré d'origine trahit le copier-coller et fait basculer ces montages du
  côté « autocollant » que Thomas rejette.

- 2026-09-28 bis : **ANNULÉ, la figure a été retirée le jour même par Thomas.** Une image dit un fait : un plan
  d'habitacle dit « c'est ma voiture », or la Caterham est encore un objectif à financer. Avant de publier une photo,
  se demander ce qu'elle AFFIRME, pas seulement si elle est belle. L'entrée ci-dessous reste comme mécanique (viseur
  or) réutilisable plus tard, pas comme contenu validé.

- 2026-09-28 (axe A, le poste de pilotage) : **les brackets d'angle or ne servent plus seulement à cadrer une photo,
  ils peuvent VISER un détail dans la photo.** Posés autour du pommeau de la boîte, ils relient l'image au chiffre
  « 5 rapports, grille en H » écrit juste au-dessus : le texte annonce, la photo prouve, le viseur fait le lien. Règle
  d'usage : un seul viseur par image, sur l'objet dont le texte parle, avec une étiquette Bebas de deux ou trois mots
  maximum. Plus que ça et on bascule dans l'infographie annotée, un autre langage. Mécanique à retenir : coordonnées en
  % de l'IMAGE (variables `--vx/--vy/--vw/--vh`), un jeu par recadrage, image en `aspect-ratio` égal à celui du fichier
  pour que le % ne dérive pas. Et une confirmation de la veille du 27/09 (Singer) : le plan SERRÉ d'un habitacle dit
  « la machine » mieux qu'un détourage entier. La bonne photo était chez Patrice, pas chez Thomas : pour une machine,
  chercher aussi dans les photos prises par l'entourage. Captures : scratchpad de la routine du 28/09 (`avant_1280`,
  `apres_1280`, `m390`, `t768`).

- 2026-09-27 (veille, angle LA MACHINE) : **un texte ne se pose jamais sur une couture.** Le hero de pilote.html a
  une bande cinéma en haut et en bas (11vh) ; la ligne « Saison 2027 / Pilote 47 » avait une marge en px, donc sa
  place par rapport à la bande changeait avec la hauteur d'écran, et le 47 se retrouvait à cheval sur la lisière
  photo/aplat. Règle : quand un élément de cadre est en unité d'écran (vh, vw, svh), ce qui se pose à côté se
  calcule À PARTIR DE LUI (variable partagée), pas à côté de lui. Contrôle : mesurer à plusieurs HAUTEURS et pas
  seulement à plusieurs largeurs, les audits de rendu passés ne faisaient varier que la largeur. Et deux
  confirmations tirées des captures du jour : le biseau sur deux coins (haut-droit, bas-gauche) est aussi celui des
  cartes de voitures de Ginetta, c'est un code du sport auto ; le fond d'un objet de marque est son propre graphisme
  agrandi (Ressence et son cadran, nous et l'emblème TP), jamais une texture importée. Captures : scratchpad de la
  routine du 27/09, `veille/` (sites) et `shot_*` / `after_*` (hero pilote avant et après).

- 2026-09-26 bis : **pour un détourage, Photoshop d'abord, le script en repli.** Le même jour, le masque
  scripté (GrabCut amorcé) et « Sélectionner le sujet » de Photoshop ont été comparés sur la même photo :
  Photoshop rend l'arceau entier et les rétroviseurs intacts là où le script laissait des tubes coupés et
  un rétro écorné. Le script reste utile pour recaler une photo et décontaminer les bords, pas pour tracer
  la silhouette. À l'œil : un objet de marque doit rester ENTIER dans un montage, un tube coupé se voit plus
  qu'un grain.

- 2026-09-26 (axe A, détourage de la Caterham du hero) : **un détourage se juge sur le fond où il vit,
  pas sur du blanc.** L'ancien fichier paraissait propre en aperçu ; posé sur le marine du hero, il
  portait un liseré clair continu (couleur du béton restée dans les pixels semi-transparents) et, sur
  l'aplat or de l'emblème, des miettes de grillage entre les tubes. Règles durcies : (1) tout détourage
  se contrôle composité sur **les deux fonds maison, marine ET or**, plus un magenta de contrôle qui
  révèle les restes ; (2) les bords semi-transparents sont **décontaminés** (couleur du pixel opaque
  voisin) avant export, sinon le fond d'origine de la photo se promène sur le site ; (3) une pièce de
  la vraie voiture perdue au détourage (ici le rétroviseur droit) se rend, même redessinée, car le
  montage McLaren que Thomas a choisi ne marche que si l'objet est entier. Captures : hero local 1280
  et DPR 2 du 26/09 (scratchpad de la routine).

- 2026-09-24 (audit de rendu 320 à 1680) : **un mot trop grand l'est par rapport à SON cadre, jamais par
  accident par rapport à l'écran.** Le vocabulaire maison vit de titres Korataki en `nowrap` volontairement
  énormes ; ce jour-là quatre d'entre eux sortaient de l'écran à 320 et une année débordait de sa plaque
  or à 1024. Règles durcies : (1) tout titre en `nowrap` a un plafond en vw (ou en `cqi` s'il vit dans
  une plaque) calculé sur la plus petite largeur, 320 ; (2) une grille qui contient un tel titre se
  déclare `minmax(0, 1fr)`, jamais `1fr` ; (3) un texte posé sous un titre en position absolue se cale
  sur la taille du titre (variable partagée), pas sur des `em` du texte ; (4) le débordement voulu
  (404 géant, emblèmes de fond) reste rogné par son cadre et commenté dans le CSS. Et côté matière : une
  photo recadrée en tranche portrait par un `cover` a sa propre version portrait, sinon le grain devient
  du flou. Captures : scratchpad du 24/09, `aud/shots` (avant et après).

- 2026-10-10 : **la clôture est un objet, elle a donc UNE frontière.** Les deux pages finissent pareil (titre à
  gauche, traits de lumière à droite) ; la règle v3 n°1 ne s'appliquait qu'à pilote.html. L'accueil prend la même
  `.diag-haut` (diagonale 2.3vw + filet or). Ce n'est PAS une licence pour filer toutes les arêtes : les diagonales
  intermédiaires de l'accueil restent nues, le filet signe l'entrée dans la dernière section. Typo : tout titre
  équilibré par `text-wrap: balance` exige des espaces insécables dans les guillemets français, sinon « » » part en
  tête de ligne (vu le 10/10 sur la revue de presse).

- 2026-09-23 bis (REFONTE v3, validée par Thomas sur prototype) : **la DA change de centre de gravité, du
  karting vers la VOITURE.** Règles qui en sortent, à tenir sur toute nouvelle page. (1) **Le damier devient
  RARE** : il reste dans le logo, la pastille des surtitres et le rappel du drapeau, jamais comme bordure,
  liseré ou arête. Une frontière se dit par la diagonale et un FILET OR de 3 px. (2) **Le montage remplace
  la photo seule** (référence McLaren Racing validée par Thomas) : emblème TP en aplat or trame fine, sujet
  détouré devant, voiture qui déborde du cadre. (3) **La plaque blanche** est la barre de menu du site :
  logo couleur sur le clair, coin bas-gauche biseauté, aplat or collé au bord droit. (4) **La palette
  s'élargit par page, pas par élément** : le VERT tient l'histoire de l'association (racines Papone), le
  ROUGE tient la page pilote en touches (point « saison », étape SERA, rail des étapes), marine et or
  restent la base partout. (5) **Des objets vrais plutôt que des icônes** : les tracés réels des circuits
  (OpenStreetMap) plutôt que des pictos, la vraie plaque 47 retouchée plutôt qu'un 47 géant. (6) **Pas de
  luxe froid** : Singer et Spyker refusés (« trop haut de gamme »), Palomino et Pas Normal Studios aussi
  (« too much ») ; stylisé, lisible, pas de surtitres partout. Références : planches Artifact
  « Inspirations TPRacing » et « Maquettes accueil TPRacing », prototype « Prototype TPRacing v3 », sources
  sur le T7 dans Communication/Refonte design site/.

- 2026-09-22 ter (demande directe de Thomas : « le site paraît encore très IA, tu ne te sers pas
  de Figma ni des montages Adobe ». Chantier : LE HERO DE L'ACCUEIL, maquette d'abord) :
  **diagnostic honnête, le défaut n'était pas dans les détails mais dans le squelette.** Le hero
  était la mise en page par défaut d'un site généré (titre à gauche, logo 3D sur un fond vide à
  droite) et l'accueil empile quatre rangées de trois cartes identiques, l'interdit n°1 de ce
  document. Des semaines de liserés et de pastilles ne pouvaient pas rattraper ça. **Méthode
  changée : montage réel, maquettes Figma, choix de Thomas, puis intégration.** Les archives ont
  donné le concept sans rien inventer : Patrice en 1987 au Championnat de France, kart n°19, DE
  FACE, et Thomas en 2020 à Château-Gaillard, kart n°20, DE FACE, même cadrage à 33 ans d'écart.
  C'est littéralement « le volant se transmet ». Deux directions maquettées dans Figma : A, les
  deux karts détourés en diptyque sur le marine ; B, les deux photos entières coupées par l'arête
  diagonale damier. Thomas a retenu A. **Règles qui en sortent.** (1) Quand l'image dit ce que
  disait le paragraphe, on retire le paragraphe : la phrase « Patrice a couru dans les années 80,
  Thomas reprend la piste » est devenue deux photos et deux légendes. (2) Un seul aplat or plein
  par écran : l'appel du hero passe en CONTOUR or (recette des boutons « Partie 1 / Partie 2 »),
  l'aplat reste au bouton de la nav. [Note du 24/10 : règle écrite pour le hero du diptyque ; le hero Caterham
  de la v3, validé tel quel par Thomas, porte un bouton or plein à côté de celui de la nav. Ne pas le « corriger »
  sans lui.] (3) L'élément trop grand est le titre, 6,78vw, calculé sur
  l'encre de « SE TRANSMET » (13,29 fois la taille de police interlettrage compris). (4) Les
  légendes se placent là où il y a du vide, mesuré sur les détourages : entre les deux casques,
  face à face, jusqu'à 790 px, puis au-dessus des karts. (5) Un détourage recadré dans une gerbe
  d'eau ne se coupe pas net, il s'éteint (masque en dégradé sur 9 %). **Pièges payés.** Les
  polices de la charte n'existent pas dans Figma : titres passés en tracés vectoriels depuis les
  vrais TTF. Photoshop, lancé par script, s'est bloqué sur « Disque de travail plein » ; le
  détourage s'est fait avec le moteur natif d'Apple, sur les originaux pleine définition. Une
  apparition `.rvl` translate son élément, et une transformation fait de l'élément transformé la
  référence de ses enfants en position absolue : avec des figures vides, les karts auraient
  sauté de toute leur hauteur pendant 0,8 s. Invisible sur une capture prise après l'animation,
  attrapé à la relecture du CSS puis prouvé par la mesure.

- 2026-09-22 bis (demande directe de Thomas : « allier Figma, Adobe pour un site encore plus
  design » ; chantier choisi ensemble = LA MATIÈRE PHOTOGRAPHIQUE) : **ce qui manquait au site
  n'était pas un effet de plus, c'était un étalonnage.** Dix photos de reportage publiées
  telles que sorties du boîtier de dix journées différentes, donc dix rendus : mesure faite
  avant tout geste (luminance moyenne, 5e centile, saturation, couleur des ombres, part de
  vert vif), et deux intruses en sont sorties, `galerie-pluie` (lum 146, saturation 9,1 %,
  aucun noir : ombres à 53/48/47) et `feed-racing` (95e centile à 140, donc aucune haute
  lumière, saturation 50,9 %). **Recette du look TPRacing, à reprendre telle quelle** :
  (1) niveaux ramenés à une cible commune, noir 0,012 et blanc 0,965, **gain BRIDÉ à 1,35** ;
  (2) courbe en S de 0,16 appliquée en LUMIÈRE LINÉAIRE, pas sur les octets sRGB, sinon les
  couleurs virent ; (3) split-tone léger, ombres tirées de 8,5 % vers le marine #1E2635, hautes
  lumières laissées neutres ; (4) verts d'herbe (teinte 52 à 108, saturation > 55) désaturés de
  34 %, masque flouté de 2 px pour ne pas découper ; (5) vibrance de 30 % pondérée par
  (1 − saturation) ; (6) masque de netteté après redimensionnement, rayon 1,1 et 88 %.
  **Trois pièges payés en essais, à ne pas repayer.** (a) La vibrance appliquée sans porte de
  luminance fait virer au MAGENTA le bruit chroma des zones sombres : la combinaison noire du
  pilote devenait rouge criard. Remède : porte `clip((lum − 0,09) / 0,22)`, la vibrance ne
  touche plus les basses lumières. (b) Un normalisateur de niveaux non bridé DÉTRUIT une image
  volontairement sombre : sur la photo studio du simulateur, il étirait le fond bleu nuit vers
  le gris clair et retirait à l'image ce qui la tenait. Une image low-key n'a pas de hautes
  lumières à aller chercher ; d'où le gain plafonné, et 1,06 seulement pour cette photo-là.
  (c) Le calmage du vert se règle PAR IMAGE, pas globalement : à 1,0 la monoplace de Magny-Cours
  restait noyée dans l'herbe, à 2,0 le fond devenait kaki et sentait le filtre, 1,5 est le point
  où la voiture se détache sans que le pré cesse d'être un pré. **Et la contrainte qui tient
  tout : le régime de la photo ne change pas.** La règle du 10/08 (reportage quasi naturel,
  duotone réservé aux montages de marque, héritage publié brut) n'a pas bougé d'un pixel :
  les trois photos d'héritage, le teaser pilote et le collage des origines n'ont pas été
  touchés. Un étalonnage rapproche des photos les unes des autres, il ne les repeint pas.
  **Note d'outillage sur la demande initiale : les tools Adobe n'acceptent AUCUNE url externe**
  (« URL domain not whitelisted » sur tpracing.github.io), seulement leurs propres assets, et
  l'upload programmatique ne marche pas depuis un chemin local. Le travail s'est donc fait sur
  un pipeline maison en PIL/numpy, appliqué aux ORIGINAUX pleine résolution retrouvés sur le
  T7 par signature d'image (1035 photos indexées) puis recadrés automatiquement par corrélation
  (erreur ≤ 0,007 sur 7 des 10). Gain caché de cette voie : repartir des originaux au lieu des
  webp publiés évite une génération de compression, et le site en ressort **30 Ko plus léger**
  qu'avant malgré des images plus détaillées.

- 2026-09-22 (axe A, la famille des CARTES CLAIRES : contact.html reprise de sa tête à sa ligne
  d'action) : journée ouverte en REGARDANT les 5 pages en CDP sans objectif préalable, et les
  trois gestes sont venus de là, aucun du backlog. **(1) Une pièce de vocabulaire se pose par
  FAMILLE, pas par page.** Le liseré damier posé le 18/08 sur les 6 cartes de l'accueil avait
  laissé les 3 cartes de contact.html avec leur barre or pleine, l'interdit même que ce chantier
  visait : cinq semaines durant, le site a porté deux signatures de carte blanche selon la page,
  dont la plus générique qui existe. Zoom x3 comparatif à l'appui avant de conclure. La recette a
  quitté le `<style>` d'index.html pour la feuille commune, avec les trois sélecteurs et la règle
  `@media print` qui va avec (le damier est un fond, le papier ne l'imprime pas, un filet or plein
  de 2 px prend le relais). **(2) La ligne d'action s'aligne par une mécanique, jamais par la
  longueur des textes.** Les boutons des trois cartes étaient à trois hauteurs (34 px d'écart à
  1280 px, variable selon la largeur) parce que chaque carte était une colonne flex isolée :
  `grid-template-rows: subgrid` leur fait partager les rangées du parent, la rangée de texte prend
  la hauteur du plus long, et les actions se posent sur une ligne à toutes les largeurs. La carte
  sans note laisse sa 4e rangée vide, échange assumé : un vide en pied de carte se lit, un bouton
  désaligné se voit. Support tranché sur caniuse et non de mémoire (Chrome 117, Edge 117,
  Safari 16, iOS Safari 16, Firefox 71, 93,5 %) : l'interdit du 18/08 sur `corner-shape` vaut dans
  les deux sens, ce que les quatre moteurs rendent est utilisable comme pièce de vocabulaire.
  **(3) La trouvaille du jour, qu'aucun audit n'avait pu voir : à 1024 px, le bouton de la carte
  email affichait « CONTACT.TPRACING@GMAIL.C ».** L'adresse de contact de l'association, tronquée
  de 901 à environ 1210 px de viewport, jusqu'à 46 px perdus. Invisible à tous les harnais parce
  qu'un test de débordement compare des BOÎTES : le bouton tient dans sa carte, la carte tient
  dans le viewport ; ce qui déborde est le TEXTE à l'intérieur du bouton, que le `overflow: hidden`
  du biseau coupe en silence. **Règle qui en découle : tout élément qui rogne (clip-path, overflow
  caché) se sonde sur `scrollWidth` contre `clientWidth`, en plus du test de boîtes ; et un libellé
  sans espace, adresse, pseudo ou référence, n'est pas du texte mais un mot unique que le navigateur
  ne coupera jamais seul.** Le remède maison n'est pas d'autoriser la coupure n'importe où mais de
  la PLACER : un `<wbr>` avant l'arobase, un autre avant « racing », et `overflow-wrap: anywhere`
  seulement en filet. Une adresse coupée à un endroit choisi reste lisible ; coupée par le hasard
  du rendu, elle devient une autre adresse. **Leçon transverse : le backlog dit ce qu'on a déjà
  compris, seule la capture dit ce qu'on n'a pas encore vu.** Écarté avec motif : le balayage or au
  survol des cartes de l'accueil transposé aux cartes de contact (un effet, pas de la matière, et
  la sobriété de contact.html est assumée depuis le 11/08).

- 2026-09-21 (axe C, veille sur LE GESTE : ce qui se passe entre le survol et le clic sur un
  bouton ou un lien, angle jamais regardé — les veilles précédentes avaient benchmarké des
  blocs entiers, jamais l'instant du contact) : 5 sites REGARDÉS en CDP (mclaren.com/racing,
  redbullracing.com, astonmartinf1.com, kosmickart.com ; patek.com et aimeleondore.com
  capturés mais bloqués par une passerelle région/cookies avant le contenu réel, comptés
  quand même pour ce qu'ils ont montré). Chaque bouton REGARDÉ en 3 états réels (survol et
  pression envoyés à Chrome par le protocole DevTools, pas simulés en CSS) avant lecture du
  code. **Trois mécanismes, trois familles, et aucune ne se ressemble** : (1) Red Bull Racing,
  pilule pleine « Read Story » : l'aplat FONCE de 9 % au survol (225,50,95 → 205,50,91, mesuré
  au pixel dans la pilule) et la pression n'ajoute rien de plus — repos et engagé, deux états
  seulement, un seul geste (foncer), rien d'autre ne bouge. (2) McLaren Racing, bouton biseauté
  « suivant » du carrousel : l'aplat orange plein devient un CONTOUR au survol (le fond passe au
  noir transparent, un filet or reste, un petit trait diagonal s'allume au coin) — l'ancien
  bouton n'aurait de sens que fixe, jamais posé deux fois d'affilée sur l'écran, ce que notre
  test des 4 questions demande depuis le 09/08. (3) Aston Martin F1, lien texte « Read the
  preview » (pas de bouton du tout, juste le mot et sa flèche accent) : au repos la flèche est
  VERTE (couleur de marque), au survol elle devient BLANCHE comme le texte et GLISSE de
  quelques pixels dans le sens qu'elle indique déjà — l'accent ne s'allume pas, il avance.
  **Ce que ces trois ont en commun, et qui manquait à la fiche de vocabulaire : un geste de
  survol n'est pas un habillage, c'est une PHRASE COURTE avec un seul verbe** (foncer, s'ouvrir,
  avancer), jamais un paquet d'effets empilés. Vu aussi hors du sujet du jour, gardé pour une
  autre fois : le hero d'astonmartinf1.com traite chaque photo de course comme un TABLEAU PEINT
  dans un cadre en bois, plusieurs cadres à des échelles et des angles différents formant un mur
  de galerie (desktop ET mobile, la composition se réordonne mais garde le principe) — aucune
  photo n'est montrée nue, chacune est un objet posé ; et kosmickart.com confirme un contre-
  exemple utile, bouton « Leggi » en parallélogramme incliné italique magenta = le gabarit
  « racing générique » que nos propres carrés biseautés à coins droits évitent depuis le début.
  **Mécanisme (3) implémenté le jour même** (actionnable sans contenu de Thomas, hors de la
  section Instagram interdite à cette routine) : la flèche ↗ de `.presse-carte .lire` et
  `.lire-duo` (section « Ils parlent de nous », accueil) glisse de 3 px en diagonale au survol
  de sa carte ou d'elle-même, `transition: transform .2s`, geste du lecteur donc pas de garde
  reduced-motion (même logique que le lift déjà en place sur ces cartes). **Mécanisme (2)
  délibérément PAS repris sur `.nav-cta` (« Devenir partenaire »)**, testé au brouillon puis
  écarté : c'est le seul bouton du site où un aplat or plein est AUTORISÉ précisément parce
  qu'il reste le même partout et toujours (règle du 18/08, chapitre 3) ; le rendre creux au
  survol retire la seule chose qui le distingue des autres liens — recette juste ailleurs,
  fausse ici, notée pour ne pas la retenter. Vérifs : 5 pages x 2 largeurs (1280/375), 0
  débordement, 0 erreur console, capture avant/après du survol regardée (le lift de carte et
  le glissé de flèche coexistent sans se gêner) ; prod à confirmer après le push du jour.

- 2026-09-13 (axe A, design ; maquettes comparées dans le scratchpad du jour, `shots/mq-*.png`) :
  **la cohérence se mesure, elle ne se sent pas.** Le défaut corrigé aujourd'hui ne se voyait pas
  en regardant une capture isolée : « Ils nous font confiance » était centré, ce qui est une
  composition parfaitement acceptable en soi. Il n'apparaît qu'en mesurant les HUIT titres de
  section de l'accueil d'un coup : sept posés à x=76, un seul centré, et c'est celui de la section
  qui parle aux partenaires. **Règle : avant de juger un bloc, mesurer la famille à laquelle il
  appartient.** Un bloc n'est pas faux tout seul, il est faux par rapport aux siens.
  Deuxième enseignement du jour, et il vaut pour tous les prochains chantiers : **un alignement
  change l'état de ce qui l'entoure.** Aligner le titre à gauche a rendu visible que le mur
  statique de logos (mouvement réduit, sans JS, impression) était centré et démarrait 35 px à côté
  de lui, avec un trou de part et d'autre de sa dernière rangée : le centrage du titre couvrait
  celui du mur. Quand on déplace une pièce, relire ses voisines DANS TOUS LEURS ÉTATS, pas
  seulement dans l'état nominal.
  Troisième point, sur la matière : le filet marine à 22 % essayé d'abord ne tient pas le vide sur
  le blanc cassé, il le laisse. Sur ce fond, seul l'or a assez de densité pour terminer une ligne,
  et il y reste un TRAIT de 2 px, jamais une surface : la règle du 18/08 n'interdit pas l'or, elle
  interdit l'aplat. Source de la forme : birelart.com, bloc « MISSION AND VALUES », relevé en veille
  le 10/08 (titre géant à gauche, petit texte à droite, filet fin dessous) ; la partie « texte à
  droite » a été écartée faute d'un fait publiable à y mettre, un compte de partenaires mêlant
  actifs et anciens soutiens aurait été vrai pour les logos et faux pour la phrase.

- 2026-09-12 (axe B, audit CONSOLE ET JS ; captures du bouton essayé puis écarté dans le
  scratchpad du jour) : **on n'ajoute pas une commande à un mouvement dont personne ne veut.**
  **Le défaut.** Le bandeau défilant démarrait seul à 39 px/s (dérive de 0,65 px/frame) et son
  unique frein était `.marquee:hover`, mort sur un écran tactile (`hover: false`,
  `pointer: coarse` mesurés à 390 px). Même défaut qu'au 06/09 sur la bande partenaires, sur les
  deux pages principales.
  **Ce qui a été essayé, et REGARDÉ.** La recette validée du 06/09, à l'identique : carré biseauté
  34 px, marine, glyphe or, liseré or, posé au bout de la bande et couché dans sa pente. En zoom x3,
  le verdict est net : dans une bande de 50 px de haut, le carré touche les deux filets or, la piste
  lui passe contre (« FEED RACING FRANCE » et une pastille damier collées à son arête, la pastille
  dépassant à droite), et l'ensemble lit comme un widget rapporté. **Une recette validée ailleurs
  n'est pas validée partout : elle l'est pour une DENSITÉ donnée.** Le bouton partenaires respire
  parce qu'il est posé dans les 16 px de gouttière d'une section ; la même pièce dans une bande
  pleine cadre de 50 px n'a aucun air autour d'elle, et l'air est la moitié du dessin.
  **Le geste retenu.** Supprimer la dérive plutôt qu'ajouter le bouton. Le bandeau ne bouge plus que
  de ce que le lecteur bouge, aucun pixel de la bande ne change, et trois règles CSS qui ne
  servaient qu'à s'annuler entre elles disparaissent (`@keyframes defile`, la règle `:hover`,
  l'annulation en mouvement réduit).
  **Règle posée**, versée aussi en section 2 : face à un mouvement automatique, l'ordre de préférence
  est (1) le lier au geste du lecteur, (2) le supprimer, (3) lui donner une commande visible. La
  commande est le dernier recours, pas le premier réflexe, parce qu'elle ajoute une pièce là où les
  deux autres ajoutent du sens.
  **Corollaire de méthode.** Avant de poser une pièce de mobilier empruntée à un autre endroit du
  site, mesurer la hauteur disponible ET l'air autour, puis juger sur une capture zoomée — pas sur
  le fait que la recette a déjà marché.

- 2026-09-08 (axe C, veille sur L'EN-TÊTE : caterhamcars.com, kartcrg.com, birelart.com,
  oscarpiastri.com, sauber-group.com, studiofreight.com, captures du jour dans le scratchpad) :
  **un point de rupture n'est pas un choix de style, c'est la largeur où la barre cesse de tenir ;
  et ce qu'une barre ne peut pas tenir doit exister ailleurs dans la page.**
  **Ce qui a été VU.** Les six sites cachent des liens quand la place manque, aucun ne les supprime.
  Caterham escamote ses huit liens sous 1 200 px, mais dans un panneau noir plein écran où ils sont
  posés en colonne EN BAS, le haut du panneau restant vide. Birel ART et CRG font de même. Piastri
  n'a que deux choses à porter (un menu, un bouton) et n'a donc rien à cacher. Audi Revolut F1 cache
  tout, même en desktop, le luxe d'une marque que personne ne cherche.
  **Ce que ça a révélé chez nous.** Notre barre supprimait deux ancres sous 820 px sans destination de
  repli, et la section « La trajectoire » n'était plus liée nulle part sur tout écran de moins de
  821 px. La coupe elle-même était une valeur ronde : mesuré, les cinq liens tiennent jusqu'à 600 px,
  et à 819 px la barre gardait 227 px de vide en supprimant deux liens.
  **Règle posée.** Sur un site SANS panneau de menu, le point de rupture d'une barre se calcule : c'est
  la largeur en dessous de laquelle le `gap` déclaré de la barre n'est plus respecté, mesurée, jamais
  arrondie au palier voisin. Et rien ne se cache sans être repris ailleurs, au pied de page si le site
  n'a pas de panneau. **Corollaire pour les prochains chantiers : avant de poser un `display: none`
  responsive sur un lien, vérifier au `grep` que la cible reste atteignable depuis au moins un autre
  endroit du site à cette largeur-là.**
  **Ce qui reste ouvert, noté ici pour ne pas le perdre.** (a) CRG fait de son marqueur d'onglet actif
  (bloc rouge plein) et de ses étiquettes de rubrique le MÊME objet ; chez nous le filet or de la nav
  ne se retrouve nulle part ailleurs, alors que la pastille damier des kickers est déjà notre étiquette
  de rubrique. (b) Notre nav solide superpose `backdrop-filter: blur(9px)` à un plateau blanc cassé
  opaque à 95 % : à cette opacité le flou n'a presque rien à flouter, donc c'est un effet, pas de la
  matière, au sens de la question 4 du test. À trancher au pixel, pas à l'intuition.
  **Contre-exemple confirmé.** Le burger carré rouge plein de Birel ART : la couleur de marque en aplat
  sur un bouton de mobilier. C'est l'interdit du 18/08 vu chez quelqu'un d'autre : l'or reste un trait,
  un contour, un texte ou un damier, et sa seule surface pleine autorisée est le bouton d'action
  « Devenir partenaire ».


- 2026-09-06 (2e passage, axe B) : **ce qui bouge tout seul se commande, et la commande se dessine
  en maison.** L'audit d'accessibilité a montré que la bande partenaires ne pouvait être arrêtée ni
  au doigt ni autrement sur un téléphone (71,2 px/s mesurés, `hover: none`). La question de design
  n'était pas s'il fallait un bouton, mais lequel : une commande de lecture est du mobilier
  d'interface, exactement le genre de pièce qui fait retomber une page dans le générique.
  **Ce qui a été décidé.** Le bouton reprend le carré biseauté du site tel quel, la géométrie des
  autres biseaux (les deux coins coupés, haut-droit et bas-gauche, 9 px sur 38), le marine en fond
  et l'or en glyphe, donc le ratio dominant/accent de la charte, et l'anneau de focus `inset` que
  tout élément détouré au `clip-path` impose ici. Le glyphe, lui, reste le pictogramme standard de
  pause et de lecture : une commande doit être comprise avant d'être belle, et chercher un signe
  malin (un damier, un drapeau) aurait rendu illisible la seule pièce de la page dont la fonction
  doit être évidente. **Règle qui en découle, et qui vaut au-delà de ce bouton : le vocabulaire
  maison habille les commandes, il ne remplace pas leur pictogramme.**
  **Placement, mesuré et non jugé à l'œil.** Le bouton est aligné sur le bord droit de la bande,
  à 16 px sous elle, c'est-à-dire le `gap` de la bande elle-même. C'est l'application de la règle
  du 10/08 (le vide se mesure, on reprend un pas déjà présent dans le bloc) à un cas nouveau : la
  commande appartient à la bande, elle prend donc le rythme de la bande, pas le pas de section.

- 2026-09-06 : **là où le sol change, le drapeau passe.** Chantier de design (axe A) : les trois bascules
  diagonales du site (accueil trajectoire et galerie, pilote appel final) reçoivent un damier or sur leur
  arête. Source : la veille du 19/08 chez Spa (spa-francorchamps.be, bannière calendrier), où la diagonale
  qui sépare la photo du texte n'est pas un bord net mais trois filets inclinés aux couleurs du drapeau
  belge. Transposé, pas copié : chez nous le signe qui passe sur l'arête est le damier, celui que les deux
  heros posent déjà en bande pleine largeur.
  **Ce que ça pose comme règle.** Une frontière entre deux sols n'est jamais nue sur ce site. Le hero se
  ferme par une bande damier, les cartes blanches s'ouvrent par un liseré damier marine et or, et
  maintenant la pente entre une section claire et une section marine porte le même signe. Trois fois le
  même mot, trois épaisseurs subordonnées (12 px, 6 px, 10 px), une seule recette par fond : or sur
  transparent quand la bande pose sur du sombre (hero, arête), marine et or opaque sur du clair (cartes).
  **Le détail qui fait que ça tient.** La bande tourne du même angle que la coupe (atan(2.3/100)) et
  dépasse au-dessus d'exactement une période du damier, recoupée par le clip du parent : les cellules
  gardent leur phase, l'arête visible est la coupe elle-même, et aucun filet clair ne peut apparaître
  entre les deux pentes, même quand la largeur de la section n'est pas 100vw à un pixel près. Vérifié
  au pixel sur 7 largeurs, pas supposé. Ce qui ne bouge pas compte autant : la bande est statique,
  rien ne défile sur l'arête, le mouvement du site reste réservé au marquee et à la ligne de course.

- 2026-09-04 : **la règle du vide vaut aussi dans le pied de page, et un monogramme ne signe que s'il est
  seul.** Veille par captures sur la CLÔTURE des pages (prodrive.com, tonykart.com, kartrepublic.com,
  ming.watch, wrc.com, desktop 1280 et mobile 390).
  **(a) Ce qui a été VU.** Chez Prodrive, la page ne se termine pas sur la grille de liens : après elle
  vient une **bande de signature** sur son propre fond (presque noir contre le blanc de la grille), qui
  ne porte que la ligne de marque en capitales et un tracé technique géant en contour débordant par la
  gauche. Le mécanisme n'est pas une marge, c'est un **changement de sol** : les deux blocs ne peuvent
  pas se toucher, y compris en mobile où la bande survit entière. Chez Tony Kart et MING, à l'inverse,
  la page s'arrête sur une grille de liens plate posée sur un aplat, et rien ne distingue la fin de ces
  deux sites de n'importe quel autre.
  **(b) Le défaut que ça a révélé chez nous.** Notre `.signature-charte` (filet + emblème or, reprise des
  bas de page de la charte) et la rangée logo / réseaux / liens du pied étaient à **0 px d'encre**, sur
  les 5 pages et à toutes les largeurs, alors que le pied laisse déjà 26 px entre cette rangée et la
  ligne légale. En mobile 390 la conséquence était visible : le TP or de la signature tombait
  immédiatement au-dessus du TP RACING blanc du pied, soit **le même monogramme deux fois dans 80 px**.
  C'est mot pour mot la règle du 10/08 (« deux blocs de nature différente ne se touchent jamais,
  l'intervalle est le pas vertical de la section ») restée non appliquée à l'intérieur du pied. Corrigé
  le jour même avec le pas déjà en place dans ce bloc, 26 px, pas une valeur choisie à l'œil.
  **(c) La règle qui en sort, et qui est neuve.** Un élément de vocabulaire n'a pas seulement besoin
  d'être RARE (règle de la pastille, 09/08) : quand c'est la **marque elle-même**, il a besoin d'être
  SEUL DANS SON ÉCRAN. Deux occurrences du monogramme dans le même coup d'œil ne font pas une signature
  deux fois plus forte, elles font une répétition de logo. Corollaire de placement : la signature de
  charte se pose là où le logo du pied n'est pas, et l'écart qui les sépare est un intervalle mesuré,
  jamais un reste de mise en page.
  **(d) Fausse piste écartée, avec sa mesure.** Le premier réflexe était de masquer l'emblème de
  signature sous un point de rupture mobile. La mesure l'interdit : l'écart entre les deux marques vaut
  0,77 à 0,83 fois la largeur de l'écran de 390 à 900 px, donc **il est constant en proportion** et il
  n'existe aucune largeur à partir de laquelle le défaut apparaîtrait. Ce n'était pas la largeur, c'était
  le contact. Un point de rupture aurait été une valeur inventée pour un problème mal nommé.
  **(e) Interdit confirmé par un contre-exemple.** Kart Republic termine sur « Seguici sui social! » et
  six icônes rondes AUX COULEURS DES PLATEFORMES (Facebook bleu, Instagram dégradé, YouTube rouge) posées
  au centre d'un fond noir : cinq palettes étrangères importées d'un coup dans le dernier écran de la
  marque. L'interdit « rangée d'icônes rondes bien alignées » du chapitre 3 tient, et nos six carrés
  biseautés monochromes sont la réponse, et on ne les colorise jamais.
  **(f) Leçon de MÉTHODE, coûteuse et à retenir pour tous les harnais de capture.** Le neutraliseur de
  reveals `*{opacity:1;visibility:visible;transform:none}` qu'on injecte avant chaque capture **détruit
  la géométrie des SVG** : le path de l'emblème TP porte un `transform="matrix(1,0,0,-1,105,39.9)"` en
  attribut de présentation, qu'un `transform:none` en CSS écrase. Résultat, l'emblème du pied sortait
  ABSENT des captures (zéro pixel or mesuré dans la zone) alors que le DOM le donnait bien à 34x24 px en
  #D49726 : un faux défaut « emblème invisible depuis toujours » qu'on a failli aller corriger, comme
  celui du 09/08 qui, lui, était réel. Neutraliseur corrigé en `:not(svg):not(svg *){...}`, et l'emblème
  a été confirmé au pixel (332 pixels or à l'emplacement mesuré). Règle : **un neutraliseur de capture
  ne touche jamais aux SVG**, et un élément « invisible » se prouve au pixel après avoir vérifié que
  l'outil de capture ne l'a pas effacé lui-même.

- 2026-08-19 : **l'or ne tient pas comme ENCRE sur le blanc cassé, et c'est le fond qui décide.**
  Veille par captures (Spa-Francorchamps, Circuit Dijon-Prenois, Darren Heath, desktop 1280 et
  mobile 390) puis mesure sur le site. Trois sites, une même leçon, et un défaut mesuré chez nous.
  **(a) Ce qui a été VU.** Spa sert le MÊME slogan de deux façons selon l'écran : sur le desktop,
  « LE TRACÉ DE VOS ENVIES » est en **contour blanc** sur une vidéo de light-painting nocturne ;
  sur mobile, le même titre est **plein blanc** sur une photo du Raidillon en plein jour. Le
  contour n'est donc pas leur style, c'est leur réglage : sur un fond pâle, ils remplissent.
  Chez Darren Heath, la démonstration par l'échec : la première ligne du titre, en graisse fine
  blanche, **disparaît** là où la photo devient claire, alors que la seconde ligne, en gras, tient.
  À Dijon, « **50 ANS** » est plein et « *DE PASSION* » est en contour — dans le même titre, mais
  sur du NOIR, où le contour a de quoi mordre.
  **(b) Ce que ça donne comme règle maison.** Plein ou contour n'est pas un choix d'esthétique,
  c'est un réglage de CONTRASTE dicté par le fond. Et son corollaire, mesuré sur nos pages :
  **l'or #D49726 sur le blanc cassé #F6F7FC vaut 2,38:1** (2,50:1 sur le blanc pur des cartes),
  sous les deux seuils utiles (3:1 pour les grands textes, 4,5:1 pour les petits). Donc :
  **sur fond clair, l'encre est MARINE ; l'or y reste un SIGNE** — pastille damier, liseré damier,
  filet, anneau de survol, arête. Sur fond sombre l'or redevient l'encre (5,7 à 7,4:1 mesurés).
  C'est exactement la doctrine du damier du 18/08 (« c'est le FOND qui décide la recette »),
  étendue de la seule trame à TOUT l'or. Appliqué le jour même aux surtitres des sections claires,
  aux libellés de presse, aux flèches de lien externe, aux survols des cartes de presse et à l'état
  actif de la nav sur fond clair (où le filet or qui glisse portait déjà le signal : la couleur du
  mot était redondante, elle est rendue au marine).
  **(c) Le chiffre géant reçoit sa recette de fond clair.** Les trois chiffres de la bande
  (2021 / 3 / 1) étaient en contour or creux sur le blanc cassé : l'élément censé être le plus fort
  de la bande en était le plus pâle. Quatre variantes construites et REGARDÉES avant de trancher
  (contour or actuel, contour marine seul, plein marine + liseré or, plein marine nu) : le contour
  marine seul lit comme un dessin technique et efface l'accent, le plein nu est banal. Retenu :
  **plein marine + liseré or de 2 px sur l'arête**, qui rend le chiffre lisible par sa masse
  (14,18:1) tout en gardant l'or dans son rôle de trait. Le vocabulaire « chiffres outline or »
  n'est pas abandonné : il garde sa forme creuse là où elle marche, c'est-à-dire sur du sombre
  (le 47 géant du hero pilote à 7,37:1, le 404 à 6,52:1, tous deux mesurés et laissés intacts).
  **(d) Interdit qui en découle, à ne plus tester** : l'or ne devient PAS un texte foncé pour
  passer le seuil. Un or assombri jusqu'à 4,5:1 tombe à #93691A, un bronze olive qui n'est plus la
  couleur de la charte. On ne corrige pas un contraste en déplaçant une couleur de marque : on
  change l'encre et on laisse la couleur de marque au signe.
  **(e) Leçon de MÉTHODE, la plus coûteuse de la journée** : le fond réel d'un élément se mesure
  **au PIXEL sur la capture**, jamais en remontant le DOM à la recherche d'un `background-color`
  opaque. Sur ce site presque tous les fonds sont des photos, des dégradés ou des voiles, donc
  `backgroundColor` vaut `rgba(0,0,0,0)` partout et la remontée finit sur le blanc du `body`.
  Le premier audit, fait ainsi, a produit **six faux positifs** — le 47 géant, la tuile
  « Plus d'images », les libellés Instagram, les deux mots or des hero — tous en réalité posés sur
  du sombre et parfaitement contrastés. Deux d'entre eux avaient déjà été « corrigés » avant que
  la mesure au pixel ne le démente, et il a fallu les remettre. Règle : pour juger une couleur,
  échantillonner la couleur dominante de la zone rendue, en excluant les pixels proches de l'encre.

- 2026-08-08 : création du document. Contenu fondé sur la charte PDF, les retours de
  Thomas consignés du 09/07 au 25/07 (rejets v1/v2 du site, favicon, carton de fin,
  jeu.html, amplitudes) et le vocabulaire déjà en production sur les 5 pages. Prochaine
  étape de veille : passer les captures des sites de référence à la grille d'observation
  de la routine et sourcer ici, capture à l'appui, ce qu'on garde et ce qu'on refuse.

- 2026-08-09 : **la graisse des labels devient une règle de DA, pas un réglage.** Source : retour
  direct de Thomas du 08/08 sur les kickers en Bebas Middle, « trop fins, ça fait présentation
  Claude IA », et bascule déjà opérée sur le dossier sponsoring (Bold 9 pt / espacement 2,8 au lieu
  de Middle 8,5 / 3,2), qui sert de référence visuelle inter-supports. Vérifié par comparaison
  rendue avant/après sur « ASSOCIATION DE SPORT AUTOMOBILE » et « LE PILOTE / N.47 » : à
  interlettrage égal la Middle se dilue sur le marine alors que la Bold tient la ligne, et le
  contraste avec le Korataki des titres redevient une hiérarchie (deux niveaux lisibles) au lieu
  d'un écart de finesse. Ce qui est entériné : **une seule graisse de Bebas est déclarée sur le
  site**, la Bold. C'est volontairement plus rigide qu'un réglage par règle : tant qu'aucune Middle
  n'est chargée, aucun label futur, aucune section reprise d'un ancien gabarit ne peut redevenir
  fine par oubli. La contrainte porte la DA à la place de la vigilance.
  Corollaire mesuré, à retenir pour les prochains chantiers typographiques : **changer de graisse
  change la largeur du texte**, donc les lignes courtes se vérifient à 320 px (ici le plus long
  kicker débordait de 5 px et repassait sur 2 lignes) ; la réponse est un palier d'interlettrage
  sur les très petits écrans, jamais un rétrécissement du corps qui casserait l'échelle des labels.
  Dernier endroit du site encore en Middle, assumé et consigné au backlog : les 3 cartes Open Graph,
  où la police est cuite dans le pixel.

- 2026-08-09 bis : **la pastille damier devient rare, donc elle redevient un signe.** Source : retour
  de Thomas le jour même sur les surtitres « robotiques ». 11 des 17 surtitres du site ont sauté, et
  avec eux leur pastille. Ce qui s'apprend ici dépasse le texte : la pastille damier ne vaut que si
  elle marque quelque chose. Posée en tête de chaque section, elle devenait un ornement de gabarit,
  exactement l'effet que la DA cherche à fuir. Il en reste 6 sur les 5 pages, chacune sur un bloc qui
  la mérite. Contrepartie vérifiée avant d'agir : une section qui perd sa pastille doit avoir une
  autre matière pour s'ouvrir. C'est le cas partout (logo couleur dégradé pour l'association, mot
  géant « Presse », 47 géant et cadres à brackets pour la galerie, emblème filigrane pour
  partenaires et contact), SAUF sur contact.html et mentions-legales.html : leurs en-têtes portaient
  un emblème filigrane resté invisible depuis toujours, en marine à 8 % sur un fond marine, faute
  d'être des `.section-marine`. Corrigé en même temps. **Règle qui en découle : avant de retirer un
  élément de vocabulaire d'un bloc, vérifier CE QUI RESTE pour le tenir, et le vérifier en capture,
  pas dans le code** ; un décor déclaré n'est pas un décor visible.

- 2026-08-10 : **le vide se mesure, et un intervalle nul est un défaut de fabrication.** Source :
  captures de goodwood.com/motorsport et de baltic-watches.com. Goodwood laisse une bande vide
  d'environ 150 px avant chaque titre de section et ne remplit jamais toute la largeur ; Baltic
  ouvre un vide franc entre son carrousel de collections et la photo d'ambiance suivante. Ce ne
  sont pas des sites « aérés » par paresse : le vide y sert à séparer deux natures de contenu, et
  il est toujours de la même taille. En rentrant sur l'accueil TPRacing avec cet œil, la jonction
  bande de logos partenaires → bandeau CTA se lisait mal ; mesure faite : **0 px**, alors que la
  section elle-même s'ouvre sur 66 px. Effet visible en capture : les tuiles blanches paraissent
  coupées par l'aplat marine, leur bord bas n'existe jamais. Corrigé à 66 px, c'est-à-dire au pas
  DÉJÀ EN VIGUEUR dans la section, pas à une valeur choisie à l'œil. **Règle : quand deux blocs de
  nature différente se suivent, l'intervalle est le pas vertical de la section, et on le vérifie
  par une mesure, pas par une impression.** Corollaire d'outillage : un harnais qui liste tous les
  écarts inférieurs à 12 px entre blocs frères trouve ces défauts en quelques secondes sur les
  5 pages, là où l'œil ne les voit que par comparaison avec un autre site.

- 2026-08-10 bis : **deux régimes photo, et la fiche « Photos » du chapitre 2 est corrigée en
  conséquence.** Elle disait que les photos du site sont étalonnées split-tone. Mesure faite sur
  les 12 photos publiées (saturation moyenne et histogramme de teinte) : les photos de galerie
  vont de 0,07 à 0,23 de saturation et sortent leurs jaunes, leurs oranges et leurs verts naturels ;
  seuls le teaser pilote, les cartes Open Graph et le collage des origines sont réellement duotone.
  Le reportage est donc publié quasi naturel, et c'est cohérent : la couleur d'un kart et d'une
  piste EST de la matière, la retirer ferait exactement le rendu lisse que la DA combat. Ce qui a
  déclenché la vérification : `feed-racing.webp` (carte « Automobile ») est la photo la plus
  saturée du site, 65 % de ses pixels dans le vert de l'herbe, et la règle mal écrite invitait à
  l'étalonner. **Leçon de méthode, plus importante que le cas : avant de « rattraper » un élément
  au nom d'une règle de ce document, vérifier que la règle décrit bien ce que le site fait
  réellement.** Une règle fausse fabrique des corrections qui abîment.

- 2026-08-11 : **le seul endroit du site que le NAVIGATEUR dessinait encore.** Audit de cohérence
  de la DA page par page (5 pages regardées en captures desktop 1280 et mobile 390, puis inventaire
  mesuré du vocabulaire par page). Résultat : une seule liste de contenu existe sur tout le site,
  les trois lignes de l'éditeur dans les mentions légales, et elle sortait en **puce ronde grise du
  user-agent**. C'est le contraire exact du vocabulaire maison, et c'est le genre de détail qui ne
  se voit qu'en regardant : dans une page dont les titres sont en Korataki avec filet or, la puce
  ronde signe le gabarit par défaut. Remplacée par le carré biseauté or. **Deux décisions de méthode
  valent plus que le correctif lui-même.** (1) La règle est posée sur `main ul` dans styles.css et
  non sur la page légale seule, alors qu'aucune autre page n'a de liste aujourd'hui : la contrainte
  vaut pour les blocs futurs, exactement comme la coupe Bebas unique du 09/08. Une DA tenue par une
  règle globale ne dépend plus de la vigilance de celui qui ajoutera la prochaine liste. (2) Le
  premier jet coupait UN seul coin ; les sept `clip-path` du site coupent tous les DEUX coins,
  haut-droit et bas-gauche. Corrigé après relecture des valeurs réelles. **Reprendre le vocabulaire,
  c'est en reprendre la géométrie exacte, pas son esprit** : une variante inventée d'un signe maison
  fabrique un deuxième langage, ce qui est précisément ce que ce document doit empêcher.
  Corollaire d'accessibilité à retenir : `list-style: none` fait perdre le rôle `list` sous
  Safari/VoiceOver, donc tout retrait de puce s'accompagne d'un `role="list"` explicite.
  **Deuxième règle FAUSSE trouvée dans ce document en deux jours** (après les photos le 10/08) : le
  chapitre 2 revendiquait des « chevrons de vitesse » comme vocabulaire en production. Vérification :
  zéro occurrence dans le CSS, dans les cinq pages et dans le JS. La fiche décrivait une intention,
  pas le site. Corrigée. À la lumière du 10/08, où une règle mal écrite invitait à abîmer une photo,
  la leçon se durcit : **une entrée de ce document ne s'écrit pas depuis le souvenir d'une idée, elle
  s'écrit depuis une mesure ou une capture, et les entrées anciennes se revérifient.**

- 2026-08-10 ter : **la forme exacte du surtitre qui aurait le droit de revenir.** L'élagage du
  09/08 a supprimé les surtitres-rubriques. Deux sites montrent la forme qui, elle, tient debout.
  goodwood.com/motorsport : « OUR » puis « FLAGSHIP EVENTS », « EXPLORE » puis « ALL THINGS
  MOTORSPORT », « THE » puis « DRIVING EXPERIENCES ». La petite ligne n'est pas une étiquette de
  rubrique, c'est le début de la phrase que le grand titre termine, et elle n'a aucun sens détachée.
  baltic-watches.com : « AQUASCAPHE MK2 COLLECTION » au-dessus de « NOW WITH A DATE ». La petite
  ligne porte le référent, sans lequel le titre ne veut rien dire. **Règle qui s'ajoute à celle du
  09/08 : si un surtitre revient un jour sur ce site, il devra être soit un fragment de phrase que
  le titre finit, soit le nom de l'objet montré. Jamais le nom de la rubrique.** Détail de mise en
  page relevé en capture, transposable au filet or maison : le filet qui accompagne le mot change
  de place selon l'alignement, des deux côtés quand le bloc est centré, à droite seulement quand il
  est aligné à gauche.

- 2026-08-12 : **une taille de texte se règle sur la boîte qui le porte, jamais sur la fenêtre.**
  Mesuré sur la tuile « Plus d'images » de la galerie de l'accueil : le handle
  `@thomaspaponeracing` était dimensionné en `clamp(.68rem, 2vw, 1rem)` alors que la largeur de
  sa case, elle, dépend du NOMBRE DE COLONNES de la galerie, qui change par paliers (3 colonnes,
  puis 2 sous 900 px, puis 1 sous 620). Les deux courbes n'ont aucune raison de se suivre : à
  950 px de fenêtre la case ne fait plus que 263 px alors que le texte reste à sa taille maximale
  et sort de 153 px, en traversant sa propre bordure. Le texte débordait sur 9 des 14 largeurs
  testées, et là où il ne débordait pas (620 px, case de 546 px) il était au contraire minuscule
  dans une grande case. **Règle : dès qu'un texte doit tenir dans une case dont la largeur est
  décidée par une grille, il se dimensionne en unités de conteneur (`cqi`) et pas en `vw`.**
  Formule utilisée, à réemployer : mesurer le rapport largeur-du-texte / taille-de-police (ici
  22,70 pour du Korataki bold en capitales), puis poser `font-size: min(<taille max>, k·cqi)`
  avec k = 100 / rapport, moins 4 % de marge. Filet de sécurité systématique en plus de la
  formule : `max-width: 100%` + `text-overflow: ellipsis`, pour qu'un cas non prévu se coupe
  DANS la case au lieu de la traverser.
  Corollaire de méthode : un contrôle de débordement qui compare les rectangles d'éléments ne
  voit RIEN ici, parce que la boîte du span fait sagement la largeur de sa case et que seul le
  texte peint dehors. Il faut mesurer le texte lui-même (`Range.getBoundingClientRect`).

- 2026-08-16 : **ce qui n'existe qu'au survol n'existe pas, et ce qu'on rend permanent se remesure.**
  Source : caterhamcars.com/fr/sport-automobile, bloc « NOS CHAMPIONNATS EN UN COUP D'OEIL », capturé en
  desktop 1280 et en mobile 390. Trois cartes de championnat y écrivent EN PERMANENCE tout ce qui les
  distingue — niveau, courses, tours, nombre de pilotes, support — en paires étiquette/valeur séparées de
  filets fins, le niveau étant porté par un `<progress value max>` natif. Rien n'attend un geste de souris.
  Appliqué au site : les trois cartes disciplines de l'accueil escamotaient leur unique ligne factuelle en
  `translateY(101%)` et ne la rendaient qu'au `:hover` ; le `:focus-within` prévu en secours ne pouvait
  jamais se déclencher, faute d'élément focusable dans la carte. Au repos, à 1280, les trois cartes étaient
  interchangeables. **Règle : une information factuelle ne se cache pas derrière un survol. Le survol
  récompense, il n'informe pas** — il peut agrandir une photo, filer un liseré, jamais porter seul un fait.
  Corollaire mesuré, plus utile encore : **un élément conçu pour être révélé une seconde n'a jamais été
  calibré pour être LU.** Le voile sous cette ligne donnait 3,86:1 en médiane et 2,81:1 sur le décile clair
  de la carte karting une fois la ligne permanente, sous le seuil AA. Repris à .95/.90 jusqu'à 54 % de la
  hauteur, il remonte à 8,80 / 6,40. **Rendre un état transitoire permanent, c'est en devenir responsable
  au contraste : on remesure, on ne suppose pas.**
  Écart assumé le même jour, et il compte autant : Caterham pose sur l'arête HAUTE de chaque carte une barre
  d'accent en dégradé (transparente à gauche, pleine à droite). Le liseré or sur l'arête est du vocabulaire
  maison, la tentation était directe. Refusé : trois cartes voisines portant le même ornement au même
  endroit, c'est la signature d'un gabarit, exactement ce que la pastille damier a appris le 09/08. Ces
  cartes manquaient d'information, pas d'un troisième signe doré. **Quand une veille propose un signe et
  que le site manque d'un fait, c'est le fait qu'on pose.**

- 2026-08-15 : **la règle de la graisse unique atteint les pixels : plus un seul texte du site en
  Bebas Middle, rasters compris.** Les trois cartes Open Graph, derniers endroits où la coupe fine
  rejetée le 08/08 vivait encore (cuite en dur dans les JPG), refaites d'un bloc depuis les photos
  sources avec bebas_bold.ttf, l'interlettrage Middle d'origine résolu numériquement sur la carte
  en ligne puis resserré de 12 % : la règle du 09/08 s'applique donc aussi hors CSS, avec le même
  ratio. Deux enseignements de méthode, mesurés sur ce chantier. (1) **Un raster de marque se
  reconstruit d'un bloc et se recale par mesures, jamais à l'œil** : géométrie relevée au pixel sur
  les cartes en ligne, corps du titre retrouvé par calcul (648 px recalculés contre 650 mesurés),
  sujets recalés par template matching (résidus finaux 0 à 8 px). Les jugements à l'œil des
  premières passes se trompaient de 30 à 130 px, et dans les deux sens. (2) **Ce que la photo
  faisait dans l'original, la copie doit le refaire par un moyen explicite** : la lisibilité de la
  fin du kicker de la carte accueil tenait à un creux sombre de la photo, pas à un choix
  typographique ; le recadrage recalé n'avait plus ce creux, une ombre marine elliptique feutrée
  rend le même service, contrôlée au chiffre (fond sous les lettres ramené de 185 à environ 110,
  blanc du carénage voisin intact à 246). Un rôle graphique n'appartient pas à l'accident qui le
  rendait : il se transporte.

- 2026-08-18 : **remplacer un ornement générique n'est pas en ajouter un, mais la recette se reprend
  au fond près.** Les six cartes blanches de l'accueil (3 arguments partenaires, 3 articles de presse)
  partageaient une recette mesurée à l'identique, barre or pleine de 3 px comprise. La tentation du
  16/08 était encore fraîche et elle a servi de garde-fou : ce jour-là le liseré or sur l'arête des
  cartes disciplines avait été REFUSÉ, parce qu'ajouter un troisième signe doré à des cartes qui
  manquaient d'information, c'est signer un gabarit. Ici le mouvement est différent et il faut savoir
  le dire : on n'AJOUTE rien, on remplace un ornement générique par de la matière maison, à nombre
  d'ornements constant. Le test de la question 4 (matière ou effet ?) tranche : une texture remplace
  un aplat. Ce qui s'apprend ensuite est plus utile que le correctif. **Une recette maison ne se
  transpose pas, elle se choisit en fonction du fond.** Les quatre variantes ont été construites et
  regardées côte à côte avant décision : le damier or-sur-transparent du hero, transposé tel quel sur
  du blanc, donne un ruban jaune pâle qui lit « taxi », et réduit à 3 px de haut il ne lit plus qu'en
  pointillés, c'est-à-dire une bordure `dashed`, un gabarit échangé contre un autre. La bonne recette
  existait déjà, marine + or, et c'est précisément celle que le site réserve à son seul élément posé
  sur du clair (la tête de la ligne de course). **Corollaire d'outillage, à retenir : un décor peint
  en FOND disparaît sur le papier.** Le liseré est un `background`, l'impression ne l'imprime pas, et
  la carte se serait ouverte par le haut sur la feuille de style d'impression de marque. Un filet or
  plein de 2 px prend le relais en `@media print` ; vérifié en regardant le PDF rendu, pas en le
  supposant. **Règle qui en découle : toute pièce de vocabulaire posée en `background` se double d'un
  équivalent en bordure pour le papier.**

- 2026-10-19 : **Un chiffre de la page est daté, et il vieillit.** Le bloc Academy montrait le calendrier 2026 trois
  jours après que le dossier sponsoring fut passé au 2027 : un site vivant se met à jour en même temps que les autres
  supports, pas au prochain audit. Règle : tout chiffre de format ou de calendrier se recoupe avec la source primaire
  notée en mémoire (`reference_caterham_academy_2027_calendrier`). Et pour la DA : **l'ordre est une donnée** quand il
  en est une. Les tracés portent leur numéro de meeting (01 à 06, or, Bebas Bold), seul endroit du bloc où l'or passe
  sur du texte en dehors du titre ; le numéro dit le calendrier sans écrire des dates provisoires. Corollaire technique :
  un tracé animé par `stroke-dashoffset` doit être remis à 0 sous `prefers-reduced-motion`, couper l'animation seule le
  laisse invisible (il l'a été depuis la v3).

- 2026-10-20 : **Le géant pour l'identité, la table pour la statistique.** Veille LE CHIFFRE sur 9 sites (fiche pilote
  formula1.com, carlossainz.es, haasf1team.com, alpinef1.com, mercedesamgf1.com, fernandoalonso.com, lewishamilton.com,
  marcmarquez93.com, vr46.com), captures 1280 et 390 dans le scratchpad du jour. Aucun ne grossit ses statistiques :
  la F1 les range en table à filets (libellé minuscule au-dessus, valeur en display), Sainz les pose en trois niveaux
  avec une puce carrée. Le grand format sert le NUMÉRO (63, 93, 46). Appliqué au bloc Academy : 170 / 5 / 12 passent
  en fiche technique, la puce carrée de Sainz devient notre mini-damier. Deux règles en sortent. (1) **Une pastille
  damier réduite se cale sur des cases de pixels ENTIERS** (3 px pour 12 px) : à 2,25 px elle devient une tache floue
  en DPR 1. (2) **Interdit constaté : aucun élément de « direct » (compte à rebours, prochaine course, position) tant
  que la saison n'est pas acquise**, même si toutes les écuries en ont : sur ce site, il mentirait.

- 2026-10-25 : **Un tracé de circuit est UN trait, la boucle qu'on court.** Le bloc Academy montrait six circuits dont
  deux (Alès, 8 chemins ; Lédenon, 3) dessinaient toutes les variantes de piste superposées : à 75 px de large, un
  enchevêtrement noir au lieu d'une silhouette reconnaissable, et une animation au défilement qui traçait huit morceaux
  à la fois. Les six passent à la seule boucle de vitesse fermée d'OpenStreetMap, contrôlée par la longueur officielle
  (Alès 2 498 m pour 2 500, Lédenon 3 138 m pour 3 150, Magny-Cours déjà juste à 4 441 m pour 4 411). Règles : (1)
  **jamais de variante, de pit lane ni de piste karting dans un tracé de calendrier** ; (2) **un `path` fermé par
  circuit, sans aller-retour** : Dijon et Val de Vienne repassaient sur un segment déjà tracé (invisible à l'arrêt,
  mais l'animation `stroke-dashoffset` y marquait une hésitation) ; (3) les six partagent la même projection
  (équirectangulaire à la latitude moyenne, ajustée au cadre 104 x 96 et centrée), ce qui garde l'échelle de chaque
  circuit dans sa propre case, comme une page de programme de course.

- 2026-11-06 : **Un mouvement d'ouverture se joue en `transform`, jamais en `height`.** Les bandes cinéma du hero pilote donnaient à elles seules un CLS de 0,105 sur
  téléphone. Le passage en `scaleY` donne le même geste à l'œil et 0,000 en prod. Règles : (1) **l'échelle fermée déborde d'une marge** (`51 / 11` et non `50 / 11`) : un transform
  n'est pas calé sur le pixel, deux aplats bord à bord laissent passer un fil de la photo ; (2) un aplat seul s'étire sans perte, une image non ; (3) **un `sizes` se déduit de la largeur mesurée
  sur plusieurs formats** : les images du montage suivent sa hauteur, plafonnée, pas la largeur de l'écran.

- 2026-11-08 : **Une capitale très large se dimensionne sur la largeur de l'écran, jamais avec un plancher fixe.** Veille
  L'INTERTITRE (mclaren.com/racing, ferrari.com/formula1, visacashapprb.com, toyotagazooracing.com, m-sport.co.uk, rapha.cc,
  kartrepublic.com ; captures 1280 et 390 dans le scratchpad du jour). Contre-exemple VU chez M-Sport en 390 : leur capitale
  étendue, de la même famille que notre Korataki, garde sa taille et sort de l'écran sur les 4 intertitres. Chez nous, le
  `clamp(1.6rem, …)` des titres presse et partenaires donnait 3 lignes à 320 px. Règles : (1) **tout titre Korataki a un
  plancher `min(<taille>, calc((100vw - 32px) / 13.8))`**, soit environ 13,8 capitales par ligne utile ; (2) **la coupure
  doit tomber sur la bascule de couleur** (blanc puis or, une ligne chacun), c'est elle qui fait lire le titre en deux temps ;
  (3) quand même ce plancher laisse 3 lignes, on ne descend pas la taille sous ~20 px : on REFORMULE, avec l'accord de
  Thomas. Et l'interdit du 09/08 sort renforcé : la numérotation « 01 / » de M-Sport et la barre oblique de TGR devant
  « / NEWS » sont deux variantes du surtitre-rubrique. Chez une écurie qui a 40 pages, elles servent à se repérer ; sur nos
  5 pages, elles ne seraient qu'un gabarit.

- 15/11 (audit accessibilité, pas de veille) : **deux règles durcies par la mesure.** (1) Un libellé ATTÉNUÉ sur fond
  sombre (étape inactive, état secondaire) ne descend jamais sous 60 % de blanc cassé : le rail de la frise de
  pilote.html était à 38 % (3,4:1 sur le marine des chapitres, capture `rail_avant_1.png` de l'audit), il passe à 60 %
  (6:1). La hiérarchie actif/inactif tient par le trait rouge de 34 px et le blanc plein, pas par l'effacement du texte.
  (2) La règle « logo couleur sur clair, blanc sur sombre » suit le fond RÉEL, y compris quand c'est le système qui le
  choisit : en contraste forcé Windows les fonds deviennent noirs ou blancs mais les images restent telles quelles, le
  logo couleur de l'en-tête finissait en T marine sur noir. Remède `content: url()` dans
  `@media (forced-colors: active) and (prefers-color-scheme: dark|light)`, sans toucher au rendu normal.

- 2026-11-16 (audit console et JS, pas de veille) : **un mouvement qui tourne en boucle se joue en `transform` et
  `opacity`, jamais en `box-shadow`.** Le point rouge « Saison 2027 » du hero de pilote.html pulsait par un `box-shadow`
  animé : trace CDP de 3 s au repos, 183 images repeintes (61 par seconde) tant que le hero restait à l'écran, contre 0
  sur l'accueil et le contact. Le halo devient un calque à part (`::after`) qui grandit et s'efface : 0 repeint, et le
  dessin est le même au pixel (planche `dot_planche.png` du scratchpad, écart maximal 3/255 à 5 instants de la boucle).
  Corollaire : **une entrée de page ne se joue que devant le visiteur.** Les pages sont pré-rendues au survol d'un lien
  (Speculation Rules) ; l'entrée de la Caterham, les bandes cinéma du hero pilote et les apparitions du haut de contact
  se jouaient donc hors écran et le visiteur arrivait sur un hero figé. Elles attendent `prerenderingchange`.


- 2026-11-19 (finition, axe A) : **tout lien qui quitte le site porte la flèche `.fl`, bouton compris.** Inventaire des
  liens externes à texte : 3 n'en avaient pas (« Page de l'association » et « @thomaspaponeracing » sur contact.html,
  « LinkedIn » de la clôture de l'accueil). Sur l'aplat or, la flèche prend l'encre du libellé (`.btn-or .fl { stroke:
  currentColor }`), sinon or sur or = invisible ; sur marine et sur fond sombre elle reste or. Exceptions assumées :
  les icônes réseaux (l'icône dit déjà la sortie), les titres de presse dont la ligne entière porte déjà « Lire ↗ »,
  et les liens dans le texte courant des mentions légales (une flèche au milieu d'une phrase hache la lecture).
  Corollaire, **le zéro de tête** : dans une rangée de chiffres Bebas, un chiffre seul se complète d'un 0 en retrait
  (blanc cassé à 32 %, `aria-hidden`) façon écran de chronométrage. « 05 rapports » s'aligne sur la numérotation 01-06
  des circuits juste au-dessus et prend la carrure de 170 et 12. Source : williamsgptech.com (« 05 Decades »), veille
  du 05/10. Le zéro reste en retrait : la donnée, c'est le 5. Captures : ch1280b.png, ch375b.png, c1280h.png du scratchpad.

- 2026-11-28 (audit qualité visuelle n°4, axe B) : **une rangée de labels qui ne tient pas sur une ligne se range en
  tableau, jamais en retour à la ligne libre.** Sur téléphone, le menu du pied laissait un lien seul sur sa 2e ligne,
  et pas le même selon la page (« Contact » sur l'accueil, « Partenaires » sur contact.html) : la marque d'une liste
  qui subit sa largeur. Sous 600 px, les liens passent en grille de 2 colonnes alignées à gauche (`repeat(2,
  max-content)`, 8 px / 34 px) : le même tableau sur les 5 pages, la rigueur d'alignement de la charte. Corollaire,
  **un label Bebas ne se coupe qu'à son séparateur** : « 18 entreprises depuis 2022 / 4 présentes à chaque saison »
  cassait « présentes à / chaque saison » en 390 ; chaque moitié est maintenant insécable (`white-space: nowrap`), la
  coupure tombe au slash, tenue jusqu'à 320. Même logique dans le texte : « Lapeyrouse, France » insécable au pied.
  Captures : z1.png, z2.png (avant), z5.png (après) du scratchpad.

- 2026-12-02 (audit des largeurs n°3, axe B) : **un titre ne touche jamais le liseré or : il se dimensionne sur sa
  ligne la plus longue, pas sur la largeur de l'écran.** Sur contact.html, « votre projet » (insécable, 14,2 em en
  Korataki) gardait un corps en `3.6vw` pendant que sa colonne rétrécissait devant l'arête biaise de la photo : de 901
  à 1320 px il en sortait, et vers 1000 px son T mordait le liseré. Le liseré est une ARÊTE, une limite franche
  entre le texte et l'image ; un texte qui la chevauche la transforme en accident. Règle : un titre posé à côté d'une
  photo à arête biaise a un corps `min(corps voulu, largeur dispo / longueur en em de sa plus longue ligne)`, et
  peut profiter du recul de l'arête à sa hauteur (ici la moitié de `--k`), jamais de plus. Corollaire typographique,
  **la ponctuation haute française tient à son mot** : « : ? ! » toujours précédés d'une insécable, une ligne ne
  commence jamais par un deux-points (vu à 1000 px sur deux blocs de contact.html). Captures : rl/cap/contact_1000_top.png
  (avant), rl/cap2/planche.png (après, 920/1000/1160) du scratchpad.

- 2026-12-03 (veille LE FOCUS CLAVIER, axe C) : **l'état de focus d'un objet de la marque reprend la silhouette de
  l'objet, et se dessine DANS sa matière.** Un bouton biseauté ne prend pas un anneau rectangulaire collé à son bord
  (rogné par le `clip-path`, il se confond avec un fond sombre et s'arrête aux coins coupés) : il prend un liseré
  intérieur de 2 px, à 4 px du bord, biseaux compris, marine sur l'or et le blanc cassé, or sur le marine. Même figure
  que le bouton, redite en filet. Source : gov.uk (le focus change la matière de l'élément, aplat + barre, au lieu d'un
  contour) et, en négatif, lusion.co (studio primé, aucun focus visible) et l'anneau bleu par défaut de MING, Manthey
  et Tony Kart (une couleur étrangère qui entre dans la page au premier Tab). Interdit corollaire : **jamais l'anneau
  bleu du navigateur ni `outline: none` sans remplaçant.** Captures : veille/btn-cmp.png (avant), veille/btn-cmp2.png
  et veille/pl-btn.png (après, 11 boutons en 1280 et 375), veille/pl-focus-*.png (les 8 sites) du scratchpad.

- 2026-12-08 (veille LA PAGE 404, axe C) : **même la page d'erreur montre du réel : une photo de Thomas sous le
  chiffre, jamais un chiffre seul sur un fond vide.** Sur 10 sites de course, les 404 qui ont une identité (McLaren :
  le pilote sous un voile rouge ; Aston Martin : un pneu pluie en gros plan ; Norris : son casque devant un « 4 4 »
  géant) posent toutes un objet ou une photo de course derrière le texte ; les autres sont des pages serveur nues ou
  des colonnes de texte propres et vides. Règle : sur un écran sans contenu, la photo est en duotone marine TRÈS bas
  (elle doit se lire en second, jamais concurrencer le chiffre outline or), elle montre le 47 et seulement le 47, et
  son sujet dit la métaphore de la page (ici les roues sur le vibreur pour « Sortie de piste »). Corollaire : un
  numéro de course autre que le 47 visible dans une photo de fond suffit à l'écarter (le n°20 sous la pluie, essayé
  le même jour). Captures : v404/P_*.jpg (les 10 sites), v404/loc_planche.jpg (après, 1280/390/320) du scratchpad.
- 2026-12-09 (finition, axe A) : **un état d'interface se dit avec les signes maison, et le damier veut dire « fini ».**
  Le bouton « Copier l'adresse » de contact.html porte au repos le carré biseauté or de 10 px (la géométrie exacte du
  signe de liste : les deux coins coupés, 3 px) et passe, une fois l'adresse copiée, à une pastille damier de 12 px
  (tuile conique 6 px, la recette des surtitres). Le drapeau à damier, c'est la fin de course : le sens existe déjà dans
  le sport, on ne dessine ni coche ni icône de presse-papiers, qui seraient un deuxième langage. Libellé Bebas Bold
  interlettré, gris au repos et marine copié, aucun aplat ni toast flottant. Vérifié au rendu à 320, 375, 1000 et 1280
  (captures repos_*.png et copie_*.png du scratchpad du 09/12). Écartée le même jour : **la flèche à deux pointes
  d'Alpine** pour « 18 entreprises depuis 2022 » : aucun signe flèche ni chevron n'existe dans le vocabulaire (constat
  du 11/08), l'importer échoue à la question 2 du test.
- 2026-12-13 (veille, axe C, LE LIEN DANS LE TEXTE) : **au survol, l'or s'épaissit, il ne se déverse jamais dans le
  texte.** Un lien dans une phrase est marine, souligné d'un filet or 1 px à 60 % décalé de 3 px ; au survol le filet
  passe or plein 3 px (l'épaisseur du soulignement de la nav et de l'adresse de contact) et le texte RESTE marine.
  Interdit constaté : passer un texte courant en or sur fond clair (2,38:1), même le temps d'un survol. Référence :
  GOV.UK, qui épaissit le trait de 1 à 3 px au survol au lieu de changer la couleur ; contre-exemples : Le Mans (texte
  et trait au rouge de marque), FIA (couleur seule, sans trait). Captures : liens-texte/P1 à P6.png du scratchpad du 13/12.
