# Site TPRacing — amélioration continue

Backlog priorisé pour la routine quotidienne. Une amélioration cohérente par jour,
charte stricte, jamais de tiret décoratif, site léger. Cocher + consigner au Journal.

## Backlog (par priorité)

- [x] PRIORITÉ ABSOLUE (demande directe de Thomas, 08/08) : les kickers et petits labels Bebas
      sont TROP FINS, « ça fait présentation Claude IA ». Le site ne charge Bebas Neue Pro
      qu'en coupe Middle (assets/fonts/bebas-neue-pro-middle.woff2, weight 400) : ajouter une
      coupe BOLD en woff2 (source de conversion : bebas_bold.ttf dans « TPRacing - SPONSORS/
      Offre 2027-2028 (sources)/ » sur le T7, nom interne « Bebas Neue Pro » = la Bold ;
      fonttools pour la conversion woff2), déclarer le @font-face weight 700 et passer en
      font-weight 700 tous les usages de --f-label (.kicker ligne ~163, lignes ~313/372/437,
      h3 ligne ~430). Garder l'interlettrage large (identité) mais avec de la matière : le
      dossier sponsoring vient de faire la même bascule (Bold 9 pt / espacement 2,8 au lieu de
      Middle 8,5 / 3,2) et sert de référence visuelle. Vérifier le breakpoint mobile
      (.kicker .95rem/.22em) et traquer les rasters où la Middle serait cuite en dur (images OG).
      FAIT le 09/08 (voir Journal). Les rasters ont été traqués : reste l'item ci-dessous.
- [x] Cartes Open Graph : la Middle y est CUITE EN DUR (kicker et ligne d'url des 3 cartes
      og-accueil.jpg, og-pilote.jpg, og-contact.jpg), elles sont donc les derniers endroits
      du site où le label reste fin. Repérées le 09/08, sciemment PAS retouchées ce jour-là :
      les scripts de génération n'existent plus, un repeint local du texte se ferait sur de
      la photo (risque d'artefact sur la vitrine sociale du site) et une reconstruction
      complète ferait dériver l'étalonnage des 3 cartes, qui doivent rester une famille.
      Chantier propre à prévoir : refaire les 3 d'un coup depuis les photos sources
      (accueil = CLV_0089 kart 324 Valence 2022 ; pilote = découpe simu ; contact = photo
      partenaires-stickers), recette PIL en mémoire projet (split-tone marine/or, midpoint
      ~158, voile marine 10 %, vignette, scrim bas, logo BLANC, supersampling x2), en
      remplaçant la Middle par bebas_bold.ttf, puis comparer les 3 côte à côte avant push.
      FAIT le 15/08 d'un bloc, famille unifiée au passage (voir Journal).
- [x] Favicon propre multi-tailles depuis l'emblème (32px, 180px apple-touch) + meta theme-color marine
- [x] Image Open Graph dédiée 1200×630 (logo + photo duotone) pour les partages LinkedIn/WhatsApp
- [x] Micro-interaction nav : soulignement or animé qui glisse sous les liens
- [x] Page pilote : renforcer la cohérence avec l'accueil (47 outline animé ou emblème 3D discret dans le hero)
- [ ] Section jalons/palmarès en badges chiffrés or sur marine (années de karting, sessions monoplace, licence…) à valider avec Thomas avant publication des chiffres
- [x] Galerie : lightbox légère au clic (vanilla JS, fermeture Échap, flèches clavier)
- [x] Photos en AVIF/WebP avec balise picture (fait 18/07 : −53 % réels)
- [x] Footer : icônes réseaux SVG maison en carré biseauté (18/07, footer pilote uniquement — entités séparées)
- [x] Page 404.html de marque (emblème contour géant + lien retour accueil)
- [x] Accessibilité : focus visibles or, contrastes AA, lien d'évitement, alt complets
      (contraste de l'or sur fond clair : question posée à Thomas au Journal du 15/07)
- [x] Diagonales de sections : pente unifiée sur celle du marquee (2.3vw = 1,3 deg)
- [x] Bande origines : parallax léger au scroll (18/07, background-position, coupé reduced-motion)
- [x] Teaser pilote accueil : montage duotone dédié (IMG_3445, frontal grille, plaque 47)
- [x] Performances : preload emblème (LCP + intro), lazy en place, images −53 % (AVIF), 0 requête tierce
- [x] Cartes disciplines : méta au survol (National/X30, iRacing, FEED Magny-Cours 2024 — sourcé posts/presse)
- [x] Complétude : page mentions légales + politique de confidentialité (17/07, données officielles JOAFE)
- [x] Complétude : bloc contact sur l'accueil (LinkedIn mis en avant + email, boutons charte)
- [x] Déclinaison du sting AE en carré 1080 pour Insta/Shorts (18/07 : Communication/Réseaux/tp_sting_1080.mp4)
- [x] Complétude PWA : manifeste web + icône 512 de marque (ajout sur écran d'accueil mobile, splash, theme-color) — 18/07
- [x] Complétude : feuille de style impression / « Enregistrer en PDF » de marque (papier à en-tête logo couleur, encre sobre, décor retiré) — 19/07
- [x] Cartes OG des pages secondaires (og-contact.jpg dédiée) + audit final de clôture 5 pages, 6 correctifs — 20/07
- [x] Perf : vidéo galerie différée à l'approche (8,9 Mo économisés au chargement de l'accueil),
      13 images sous la ligne de flottaison en lazy, fetchpriority sur le LCP de pilote.html — 27/07
- [x] Audit accessibilité complet + correction des débordements réels sous 414 px (nav, galerie, contact, 404),
      bouton marine enfin défini pour contact.html, cibles tactiles de nav à 24 px, lightbox annoncée — 02/08
- [x] Audit qualité visuelle par bords zoomés de toutes les images publiées : 3 bandes noires incrustées corrigées
      (Le Mans 1980 remasterisée en 16:9 depuis la diapo originale, photo partenaires et duel Valence recadrées) — 04/08
- [x] Galerie de l'accueil : la tuile « Plus d'images » débordait de sa case (handle dimensionné en vw
      alors que la case dépend du nombre de colonnes) et la légende de la vidéo perdait son lieu et son
      année dans les points de suspension sous 414 px ; la tuile prend au passage les brackets or des
      autres cases (12/08)
- [x] Les six cartes blanches de l'accueil (3 arguments partenaires + 3 articles de presse) portaient la même
      barre or pleine de 3 px en tête, sur fond blanc : la signature de carte la plus générique qui existe, et
      le seul endroit du site où l'or servait d'aplat sur du clair. Remplacée par le liseré damier marine + or
      de la ligne de course (18/08, voir Journal)
- [ ] Emblème 3D : version animée légère en hero (séquence AE ou sprite au scroll) si le poids reste raisonnable
- [ ] Section actus/prochaines échéances (structure seulement, contenus à valider avec Thomas)
- [x] Accueil : mur de partenaires « Ils nous font confiance » (18 logos)
- [x] Partenaires : bande défilante automatique, actifs 2026 et plus gros soutiens en tête (demande Thomas 17/07)
- [x] Feed Insta : carrousels, les photos du post défilent au survol de la tuile (demande Thomas 17/07)
- [x] Pilote : section « Derniers posts » Instagram (feed maison, réels prêts à jouer au scroll)
- [x] Accueil : section « Ils parlent de nous » (2 articles Le Progrès + interview MyCitee en 2 parties)
- [x] Feed Insta : automatiser le rafraîchissement (tâche planifiée dédiée maj-feed-insta-site,
      quotidienne à 10 h, via le Chrome connecté ; validée par Thomas le 17/07)
- [x] Les deux sections de clôture (accueil « Envie d'écrire la suite avec nous ? », pilote « La suite s'écrit
      maintenant ») étaient des plaques marine VIDES : la première laissait sa moitié droite nue, la seconde était le
      dernier bloc centré-symétrique du site. Elles portent désormais les traces de pneus Caterham de l'intro (même
      fichier, la 47 en or), texte à gauche. FAIT le 06/10 (voir Journal).

- [x] Les deux pages finissent par la même clôture (titre à gauche, traits de lumière à droite), mais celle de
      pilote.html entrait par l'arête maison (`.diag-haut` : diagonale 2.3vw + filet or) et celle de l'accueil par un
      raccord DROIT blanc sur nuit, sans matière. Même objet, même frontière : l'accueil prend `.diag-haut`. Au passage,
      revue de presse : `text-wrap: balance` sur les titres (veuve « parties » à 1280) et guillemets français à espaces
      insécables (sans eux, l'équilibrage rejetait « » » en tête de ligne). FAIT le 10/10 (commit 53242c0).
- [x] Constat du 10/10 : le filet or de `.diag-haut` fait 3 px mais le `clip-path` de la section en
      rogne la moitié haute, il en reste environ 1,5 px visibles (zoom x2 à 1280), sur les DEUX pages. C'est l'état
      validé depuis le 23/09 ; le passer à 3 px pleins (décaler le filet de 1,5 px sous l'arête) changerait la clôture
      de pilote.html aussi, à regarder un jour de design avec un avant/après.
      FAIT le 18/10 avec l'avant/après mesuré (commit 4f8e37c) : filet sous la coupe, 2,4 à 3,3 px visibles.

- [x] Accueil, tracés d'Alès, Magny-Cours et Lédenon : ils superposent plusieurs variantes de piste (8 chemins pour
      Alès), contrairement aux 3 tracés du 19/10 qui suivent une seule boucle. Les refaire par la même méthode (graphe des
      voies OSM, cycle le plus long, contrôle par la longueur officielle) pour que les 6 parlent la même langue.
      FAIT le 25/10 (commit 21a1fbc) : Alès et Lédenon refaits, Magny-Cours était déjà la boucle GP seule ; Dijon et Val de
      Vienne nettoyés d'un aller-retour parasite.

### Chantier du 15/11 (axe A) : les canaux de contact.html prennent un ordre

- [x] **Les 3 cartes de contact étaient identiques au même format**, l'interdit « template » de la DA (constat en
      REGARDANT les 5 pages à 1280 le matin, pas tiré du backlog). Les canaux n'ont pourtant pas le même rôle : l'email
      porte les dossiers de partenariat. Fait (commit 27c9e51) : la carte email devient un bandeau pleine largeur, texte
      à gauche, l'adresse elle-même en Bebas 44 px marine soulignée d'or à droite (le lien, plus de bouton), cadre à
      brackets d'angle `.frame` ; LinkedIn et réseaux se rangent dessous, deux par deux, boutons toujours sur une ligne.
      Textes inchangés. Le subgrid du 22/09 est retiré (plus de rangée de trois à aligner).
- [ ] Écarté le jour même : l'email en grande case sur deux rangées à gauche (1,3fr / 1fr). Regardé à 1280 : 280 px de
      blanc plat au milieu de la carte, la « plaque sur fond vide » de la liste des interdits.

- [x] **Police de secours calée sur Inter** (audit perf du 04/12) : l'échange Arial → Inter changeait le nombre de lignes
      de 51 blocs sur 502 et faisait sauter le hero mobile de 27 px (CLS 0,046). `@font-face 'Inter secours'` (local Arial,
      size-adjust 106.2 %, ascent 91.22 %, descent 22.71 %) : 5 blocs sur 502, CLS 0 en prod. FAIT le 04/12 (cd5e6a7).

### Idées de la veille 13/12 (angle neuf : LE LIEN DANS LE TEXTE, comment un site de course marque un lien au milieu d'une phrase, au repos et au survol)

Sites regardés en 1280 et 390, repos et survol, crops zoomés autour de chaque lien + styles calculés (`liens-texte/scan.py`
du scratchpad) : GOV.UK (vehicle-tax), FIA (une actualité), 24h-lemans.com (une actualité), Hodinkee (un article),
FIA WEC (une actualité), FIA Karting (une actualité) ; Petrolicious et Singer n'ont montré que des liens de bandeau cookies.
Sans lien dans le texte de leurs actualités : McLaren (heritage), The Race, Motorsport.com, Formule E, Alpine, Rapha,
Kinfolk ; newsroom.porsche.com a renvoyé sa 404 ; Williams, Norris : aucun article trouvé depuis l'accueil.

- [x] **Au survol, c'est le trait qui s'affirme, pas le texte qui change de couleur.** VU chez GOV.UK : lien souligné
      1 px décalé de 3 px au repos, et au survol le trait passe à 3 px (`text-decoration-thickness: 1px` → `3px`), la
      couleur fonce à peine. Le Mans (fond marine profond, texte blanc) fait l'inverse : texte ET trait passent au rouge
      de la marque au survol ; FIA WEC retire le soulignement ; FIA et FIA Karting n'ont aucun trait (couleur seule) ;
      Hodinkee dessine un trait fin en `linear-gradient` de fond (tuile 2 x 2,1 px), inchangé au survol.
      **Constat chez nous** : `.legal-corps a` (mentions-legales.html) et `.contact-info a` (contact.html) passaient
      au survol en TEXTE OR sur fond clair, 2,38:1, la question jamais tranchée de l'or sur clair, sur du texte courant
      de 15 à 16 px. **FAIT le 13/12 (commit 899bf62)** : le texte reste marine, le filet or 1 px à 60 % devient or plein
      3 px au survol, transition 0,15 s seulement si le mouvement n'est pas réduit. Pourquoi c'est TPRacing : l'or reste
      à sa place d'accent (un filet, jamais le texte), et le geste est celui du soulignement or de la nav et de l'adresse
      de contact (3 px) : le lien survolé prend l'épaisseur des liens de marque.
- [ ] Laissé, à regarder à froid : **`.contact-adresse` (la grande adresse de contact.html) passe encore en or au
      survol** (Bebas 44 px, 2,38:1, sous le seuil de 3:1 même en grand). Elle porte déjà au repos le filet or 3 px, donc
      le même geste ne suffit pas : pistes, un filet qui passe à 5 px ou le carré biseauté qui s'allume ; ne pas toucher
      sans un œil neuf, c'est le point focal de la page.
- [ ] Écarté : **le texte en gras pour les liens (Le Mans)**. Dans un texte en Inter 400, le gras ferait concurrence aux
      titres Korataki et casserait le gris typographique des mentions légales.
- [ ] Écarté : **le lien sans trait, couleur seule (FIA, FIA Karting)**. En marine sur gris bleuté, un lien sans trait
      ne se distingue plus du texte (critère 1.4.1 : la couleur seule ne suffit pas).
- [ ] Écarté : **le trait dessiné en dégradé de fond (Hodinkee)**. Mécanisme d'avant `text-decoration-thickness` ;
      il perd le saut des jambages (`text-decoration-skip-ink`), que nos captures montrent net sous « p » et « q ».

### Idées de la veille 08/12 (angle neuf : LA PAGE 404, ce qu'un site de course montre quand le lien ne mène nulle part)

Sites regardés sur une URL inexistante, en 1280 (haut + bas de page) et en 390 (DPR 2) : mclaren.com/racing,
williamsf1.com, astonmartinf1.com, landonorris.com, charlesleclerc.com, oscarpiastri.com, premaracing.com,
tonykart.com, kartrepublic.com, ressence.eu (hors sport auto), puis notre 404 en prod. Morts ou inexploitables pour
l'angle : birelart.com (ERR_HTTP_RESPONSE_CODE_FAILURE), lusion.co (rendu client, renvoie 200 et un écran de
chargement, aucune 404).

- [x] **Une vraie photo sous le chiffre** (VU chez McLaren : Norris en combinaison papaya, main sur le visage, sous
      « 404 / PAGE NOT FOUND » en blanc sur un voile rouge sombre ; chez Aston Martin : gros plan d'un pneu pluie,
      « ERROR 404 / Page Not Found » posé en bas à gauche ; chez Norris : son casque en 3D PAR-DESSUS un « 4 4 »
      géant jaune fluo, les deux 4 coupés par l'objet). Les 3 meilleures 404 du lot posent du RÉEL derrière leur
      chiffre ; les 6 autres sont soit nues (Prema « Not found » en Courier, Tony Kart page Apache, Kart Republic
      phrase italienne sur gris), soit propres et vides (Williams, Piastri, Ressence). Mécanisme McLaren/Aston : photo
      plein cadre en `background`/`img` cover sous un voile sombre, texte blanc en bas. Notre 404 n'avait AUCUNE photo
      (signal « template IA » de la liste des interdits) alors que son 404 outline or et son « SORTIE DE PISTE » sont
      déjà les plus construits du lot. **Pourquoi c'est TPRacing** : la photo est le kart n°47 de Thomas, roues sur le
      vibreur (la limite de la piste, littéralement), en duotone marine ; le 404 outline or reste le seul élément trop
      grand. FAIT le 08/12 (1061062) : `fond-404.avif/.webp` (1600, 43 Ko) et `-m` (780, 24 Ko) depuis l'ORIGINAL
      IMG_3486 du 09/03/2024 (retrouvé par `Etalonnage site/match.py`, distance 0,000 avec frise-kart-gold), script
      `/Volumes/ TPT7/TPRacing/fond_404_build.py` ; voile `--voile` 50 → 42 % puis marine en bas ; le casque tombe
      derrière le premier 4 du chiffre en 1280 comme en 390 (le geste Norris, sans 3D). Texte blanc à 7,4:1 minimum
      sur la photo (pixel le plus clair derrière le paragraphe, 320 à 1680).
- [ ] Écarté : **la photo du n°20 sous la pluie** (frise-kart, la plus belle matière du lot, gerbe d'eau dorée en
      duotone). Essayée puis abandonnée : le numéro 20 se lisait sous le texte, et seul le 47 se met en avant.
- [ ] Écarté : **la blague du chien** (Leclerc : « même Leo, son fidèle compagnon, a perdu la piste ici », photo de
      son chien). Le ton est personnel et drôle mais il faudrait une photo et une phrase de Thomas ; notre « Sortie de
      piste » fait déjà la métaphore de course. Si Thomas veut un clin d'œil perso, c'est une question pour lui.
- [ ] Écarté : **la liste d'aide** (Williams : « vérifiez l'URL, revenez à l'accueil, contactez-nous » en puces).
      Registre de support technique, nos 2 boutons disent la même chose en 2 gestes.
- [ ] Constat SEO : **Williams et Aston Martin servent leur page d'erreur en HTTP 200** (soft 404, Google peut les
      indexer comme des pages vides). La nôtre répond 404 avec `noindex, follow` : rien à changer, à garder.

### Idées de la veille 06/12 (angle neuf : LE MENU SUR TÉLÉPHONE, ce qu'un site de course montre quand on ouvre sa navigation en 390)

Sites regardés en 1280 (haut + milieu) et en 390 (haut, menu ouvert à 250 ms puis à 1,7 s, puis menu défilé), le
bouton du menu cliqué à ses coordonnées : mclaren.com/racing, astonmartinf1.com/en-GB, manthey-racing.de/en, tonykart.com,
plus birelart.com et williamsf1.com en 390 (haut seulement). Puis la barre de TPRacing sur les 5 pages en 320 et 390, en
haut de page et après défilement. Angle jamais benchmarké : TPRacing n'a PAS de menu repliable, aucun jour de veille n'avait
vérifié si c'était un manque.

Ce qu'on a VU :
- **Les 6 sites cachent leur navigation derrière un bouton à trois traits**, et le tiroir ouvert est partout le même
  objet : une liste de 7 à 10 mots en police de texte, alignée à gauche, sur fond plein, la moitié basse de l'écran vide.
  Manthey : plein écran blanc, liste DIN fine, et la flèche rouge du carrousel de la page qui passe PAR-DESSUS le tiroir
  (défaut de z-index). Aston Martin : la photo du hero floutée derrière la liste (`backdrop-filter: blur(22.5px)` sur
  `rgba(0,0,0,.35)`, classe `global-header__backdrop`), soit le glassmorphism de nos interdits. Tony Kart : voile sombre
  et sablier, le tiroir ne s'ouvre pas dans le temps de la capture. McLaren : tiroir blanc, 7 entrées à flèches, et la
  seule trace de marque est EN BAS : deux plaques à coin coupé (« Racing Club » papaya, « Gift » gris), mécanisme
  `chamfer-lg` = `clip-path: polygon(calc(100% - 18px) 0, 100% 18px, 100% 100%, 0 100%)`, un seul coin biseauté de 18 px.
- **Aucun tiroir ne garde l'appel à l'action visible** une fois fermé : en 390, le seul geste qui compte (rejoindre,
  acheter) est à deux touches de distance, et un visiteur ne voit en arrivant que logo + trois traits.
- **TPRacing, 5 pages x 320 et 390** : la plaque blanche biseautée garde logo, « Le pilote », « Contact » et le bloc or
  « Devenir partenaire » TOUJOURS visibles (cibles 36 à 60 px de haut à 320, aucune sortie de cadre), le soulignement or
  marque la page courante sur pilote.html et contact.html. Rien n'est caché sauf les deux ancres internes de l'accueil
  (L'association, Le projet Caterham), qu'on atteint en défilant. Le site a 4 destinations : la barre entière TIENT.

Décision :
- [ ] Écarté avec motif : un menu repliable (« burger ») en mobile. Il cacherait l'appel « Devenir partenaire », que
      la barre actuelle montre en permanence, pour ranger 4 liens qui tiennent déjà ; et le tiroir ouvert vu chez les 6 sites
      est l'objet le plus générique du web (liste en police de texte sur fond vide). Ne se reposera que si le site dépasse
      5 destinations, et alors le tiroir devra parler la langue maison (voir DA, entrée du 06/12).
- [ ] Écarté avec motif : la photo floutée derrière un menu (Aston Martin). Glassmorphism, interdit nommé de la DA.
- [ ] Écarté avec motif : les plaques à coin coupé de McLaren. Rien à importer, c'est déjà notre bouton biseauté
      (`.btn`, bloc or de la nav) ; le constat confirme que le biseau est un code partagé du sport auto, à garder.
- Morts ou non capturés ce jour : aimeleondore.com et lusion.co (aucune capture produite, coupure réseau pendant le run
  puis délai dépassé), porsche.com motorsport (coupure réseau), birelart.com en 390 (bandeau cookies sans refus).

### Idées de la veille 03/12 (angle neuf : LE FOCUS CLAVIER, ce qu'un site de course montre quand on le parcourt à la touche Tab)

Sites regardés en 1280 (3 vues) et 390 (3 vues), PUIS parcours Tab de 6 à 7 éléments en 1280 avec capture zoomée
(DPR 2) de chaque élément focalisé et relevé des styles calculés (`outline`, `outline-offset`, `box-shadow`, fond) :
mclaren.com/racing, williamsf1.com, birelart.com, tonykart.com, manthey-racing.de, ming.watch, lusion.co, et hors
sport gov.uk (la référence d'accessibilité). Même parcours sur les 5 pages de TPRacing (146 éléments). Angle jamais
benchmarké : les audits d'accessibilité vérifiaient que le focus EXISTE, aucun ne l'avait regardé comme un objet de DA.

Ce qu'on a VU :
- **Seuls 2 sites sur 8 dessinent leur focus.** McLaren : contour papaya 2 px décalé de 4 px (`outline: auto 2px
  rgb(255,128,0); outline-offset: 4px`), qui suit l'arrondi du lien ; c'est la couleur de marque qui signe l'état.
  GOV.UK : le focus n'est PAS un contour mais un changement de matière DANS l'élément, aplat jaune + barre noire
  dessous (`background: #fd0; box-shadow: 0 -2px #fd0, 0 4px #0b0c0c; outline: 3px solid transparent`, l'outline
  transparent ne servant qu'en contraste forcé).
- Williams : filet turquoise de 1 px, presque invisible sur leur marine. MING, Manthey, Tony Kart : anneau bleu par
  défaut du navigateur, hors charte (MING ressort en double bleu et blanc sur ses capitales noires). Birel : le focus
  n'est que le gris de survol de son méga-menu. Lusion (studio primé) : `outline: 0` partout, AUCUN focus visible,
  contre-exemple net.
- Chez TPRacing : l'anneau deux tons (marine + or) est cohérent sur les liens, les logos du mur, les réseaux (aplat or,
  la logique GOV.UK). MAIS les **boutons biseautés** portaient un anneau marine 3 px collé à leur bord, à l'intérieur
  (le `clip-path` rogne tout ce qui sort) : sur un fond sombre, il se fondait dans le fond et le bouton semblait juste
  rétrécir de 3 px (capture avant/après regardée : btn-cmp.png du scratchpad), et l'anneau rectangulaire disparaissait
  le long des deux coins coupés. 8 boutons or sur 11 sont posés sur du sombre.

- [x] **Le focus d'un bouton biseauté est un liseré intérieur qui reprend sa silhouette.** FAIT le 03/12 (commit
      f4cea42) : `.btn::before` en `inset: 4px`, fond marine profond (or sur `.btn-marine`), découpé par un polygone
      évidé `polygon(evenodd, …)` (contour extérieur à biseaux de 10 px, contour intérieur 2 px plus loin à biseaux de
      11 px), `opacity` 0 → 1 au `:focus-visible` ; outline transparent décalé de -8 px pour le contraste forcé. Le
      liseré reste DANS l'aplat, donc lisible sur clair comme sur sombre, et suit les deux coins coupés. Vérifié sur les
      11 boutons des 4 pages qui en ont, en 1280 et 375, 0 erreur console. Pourquoi c'est TPRacing : c'est le carré
      biseauté de la marque redessiné en filet, la même figure que le bouton, pas un anneau générique ; et c'est la
      leçon GOV.UK (le focus change la matière de l'objet) dite avec notre vocabulaire.
- [ ] **`nav .nav-cta` garde l'anneau intérieur collé au bord** : il est posé sur la plaque blanche de la nav, donc
      lisible, et il n'est pas biseauté. Laissé tel quel ; à reprendre seulement si le bouton de nav prend un jour le biseau.
- Écartée : **le contour en couleur de marque décalé (McLaren)** pour les liens. Nos liens ont déjà l'anneau deux tons
  qui fait la même chose avec la règle logo de la charte (sombre sur clair, or sur sombre) ; le passer en or seul le
  rendrait invisible sur le blanc cassé (constat du 15/07). Rien à importer.
- Écartée : **la flèche ↗ qui déborde de l'anneau** sur « Partie 1 / Partie 2 » et « LinkedIn » (elle glisse de 3 px
  au focus et sa pointe franchit le contour). Regardée au zoom x2 : elle se lit comme une flèche qui sort du cadre,
  cohérente avec son sens ; pas un accident à corriger.

Morts ce jour : premapowerteam.com (`ERR_SSL_PROTOCOL_ERROR`), manthey.com (délai dépassé, le site est
manthey-racing.de) ; birelart.com rend une page blanche en 390 headless ; ming.watch ne défile pas en 390 (conteneur
de défilement interne).

### Idées de la veille 01/12 (angle neuf : LA GALERIE, comment un site de course montre une SÉRIE de photos)

Sites regardés en 1280 (3 vues) et 390 (3 vues) : williamsf1.com (article « In Photos: Our gallery from Qatar »),
akkodis-asp-team.com/fr/medias-photos-et-videos.php, magnumphotos.com (hors sport auto : la photo comme marque),
pierregasly.com/collections/the-gallery ; puis nos chapitres de pilote.html en 1280 et 390. Morts ou hors sujet ce jour :
williamsf1.com/gallery et astonmartinf1.com/en-GB/gallery (pages 404), media.astonmartinf1.com (portail presse derrière
connexion), jota-sport.com (domaine inexistant), unitedautosports.com (pas de galerie, carrousel d'actus seulement).

- [ ] **Le damier de photos** (VU chez Akkodis ASP) : mosaïque pleine largeur SANS gouttière ; chaque ligne = un grand carré
      vidéo (50 %) + 4 petits carrés (2 x 2), lignes alternées en `flex-direction: row-reverse` ; toutes les photos en
      `filter: grayscale(100%)` sur fond `#000`, et les cases `.img_wrapper:nth-child(4n+2)` et `(4n+3)` (la diagonale du
      2 x 2) à `opacity: .35` : la mosaïque se lit comme un DRAPEAU À DAMIER fait de photos ; couleur et pleine opacité
      rendues au survol (`grayscale(0)`). En 390 : 2 colonnes, une grande case pleine largeur toutes les 3 rangées.
      **Pourquoi c'est TPRacing** : le damier est l'emblème ; une série de photos qui forme un damier marine (cases éteintes
      sur `--marine`, pas sur noir) et photos duotone, c'est le vocabulaire maison appliqué à la matière photo, pas un effet
      importé. **Bloqué** : le site n'a plus de galerie depuis la v3 ; en créer une = nouvelle rubrique → question à
      Thomas. Si oui : cases éteintes en duotone marine (pas en gris), survol qui rallume en couleur, survol inutile en
      tactile donc en 390 une case sur deux allumée à l'entrée dans l'écran (`animation-timeline: view()`, coupé en
      mouvement réduit). Rien à brancher hors ligne aujourd'hui (le T7 n'était pas monté).
- [x] **Constat de validation, rien à faire** : nos chapitres de pilote.html font DÉJÀ ce que fait le meilleur des sites vus
      (photo pleine + case photo + aplat de couleur, zéro gouttière, en 1280 comme en 390) ; c'est l'alternance photo / aplat
      qui fait le damier. Ne pas y ajouter de gouttière ni de coins arrondis (ce serait la grille de vignettes générique).
- [ ] ~~**La galerie en colonne étroite** (VU chez Williams : grille 3 colonnes de ~150 px avec 4 px de gouttière, centrée
      dans ~450 px à 1280, le reste de l'écran marine vide)~~ ÉCARTÉE : c'est le format d'un corps d'article, à 1280 les
      deux tiers de l'écran sont vides. À retenir quand même : les 20 photos de Williams partagent UN étalonnage (nuit, bleu
      de l'équipe) et c'est ce qui en fait une série ; c'est notre règle du duotone, déjà en place.
- [ ] ~~**Le tirage en situation** (VU chez Gasly : chaque photo vendue montrée encadrée dans un intérieur)~~ ÉCARTÉE : c'est
      une boutique de tirages, rien à vendre chez TPRacing ; et des intérieurs de magazine importent un langage étranger.
- [ ] ~~**La photo d'ouverture plein cadre avec passe-partout blanc** (VU chez Magnum : une seule photo de 600 px de large
      sur 1280, marge blanche régulière, texte minuscule centré dessous)~~ ÉCARTÉE : c'est la grammaire d'une agence photo
      (la photo est le produit) ; chez nous la photo sert le pilote, et nos ouvertures sont déjà des montages pleine largeur.

### Idées de la veille 27/11 (angle neuf : LE PREMIER ÉCRAN SUR TÉLÉPHONE, ce qu'un site de course montre en 390 x 844 avant le premier geste)
Regardés en 390 (DPR 1, user-agent iPhone, bandeaux cookies refusés) puis en 1280, 3 vues chacun : charlesleclerc.com,
oscarpiastri.com, verstappen.com, premaracing.com, manthey-racing.com, tonykart.com, birelart.com, baltic-watches.com.
Morts pour la capture : landonorris.com en 390 (« Please rotate your device », site pensé paysage), kartrepublic.com
(page d'attente de 1 234 px, rien à juger). Puis nos 5 pages en 390 x 844 et 390 x 667, comparées.
- [ ] Recoupement, rien à faire : **le premier écran s'arrête avant le bas et laisse entrer la section suivante.** VU chez
      Baltic (hero de 571 px fixé en mobile, `h-[571px] md:h-screen`, le titre « DES MONTRES INSPIRÉES » entre en entier
      sous le hero), Manthey et Tony Kart. Chez nous : l'accueil le fait déjà (la Caterham déborde du hero, le titre de « Le
      volant se transmet » entre en bas), contact aussi (la carte email entre). pilote.html ferme son premier écran par la
      bande cinéma basse (93 px de nuit), choix validé de la v3 : laissé.
- [ ] Idée en réserve, À SOUMETTRE À THOMAS : **le numéro en matrice de points façon tour de chronométrage.** VU chez Piastri :
      le 81 dessiné en points bleus allumés sur une trame de points éteints, sous la bio (`canvas` de 334 x 188). Pourquoi
      ce pourrait être TPRacing : la trame de points existe déjà dans l'emblème TP de l'accueil, et le panneau lumineux
      parle de course. Mais le 47 est une marque en Korataki (contour or, plein or), le passer en points c'est changer de
      lettre, donc test n°2 douteux : pas sans accord, et seulement comme variante d'un seul endroit.
- [ ] Recoupement : **la signature manuscrite posée sur le portrait** (VU chez Piastri, blanc sur photo plein cadre, sous
      « STAY READY. STAY FOCUSED. STAY FAST. ») = l'item signature du backlog, toujours en ATTENTE d'un scan de Thomas.
- [ ] Recoupement : **la date en titre** (VU chez Baltic, « UNE NOUVELLE SILHOUETTE / 1ER DÉCEMBRE » en très grand dans le
      hero) = l'item « la prochaine échéance s'écrit en phrase », toujours en ATTENTE d'une date réelle.
- [ ] Constat qui durcit une règle existante : **écrire sur une photo sans la teinter, c'est perdre le titre.** VU chez
      Tony Kart en 390 : titres blancs en ombre portée sur photos claires et logos (« OTK Kart Group dà il benvenuto a LA
      Motorsport » illisible sur les logos). Règle DA du 10/08 « on teinte quand on écrit dessus » confirmée par l'échec.

Écartées, avec le motif :
- **Le damier pixelisé qui balaie le texte** (VU chez Leclerc : rectangles noirs en cascade qui passent sur la bio pendant
  la transition). Le damier est rare depuis la v3, et un mouvement automatique qui recouvre le texte va contre la règle
  du 12/09 sur le mouvement. Test n°4 : un effet.
- **« EXPLORE MORE » et trois chevrons vers le bas** (VU chez Verstappen). Nos chevrons de vitesse disent la vitesse, pas
  « faites défiler » ; un indicateur de défilement est un signal de gabarit, et nos premiers écrans montrent déjà la suite.
- **Le hero en carte encadrée de marge** (VU chez Manthey en 390 : la photo posée dans un bloc noir avec 16 px de bord). C'est
  la plaque sur fond vide de la liste des interdits.
- **Le mot géant coupé par les deux bords** (VU chez Leclerc, « HARD WORK » en condensé blanc sur gros plan de l'œil).
  Bel exemple de « un élément trop grand par écran », mais notre élément trop grand existe déjà sur chaque premier écran
  (Caterham, nom du pilote, 404 en contour) : rien à ajouter.

### Idées de la veille 23/11 (angle neuf : LE CALENDRIER, comment un site de course présente ses manches et ses circuits)
Regardés en 1280 et 390 : IndyCar, Formule E, Spa, Magny-Cours, MotoGP et F1 (ces deux-là en partie masqués par le
bandeau cookies). Échec : WEC (consentement), caterhamcars /calendar (renvoie à l'accueil), imsa et williamsf1 /schedule
(404). lemans.org (ACO) regardé mais sans calendrier sur l'accueil.
- [x] **Le nom du lieu porte la case** (VU : IndyCar en capitales larges noires et ville en petit, Formule E nom plus gros
      que « R01 · 16 January 2027 », MotoGP « 1 THAILAND » chiffre maigre et nom gras). Chez nous numéro et nom étaient à la
      même taille, le nom en gris. Pourquoi c'est TPRacing : les six tracés or sont les vrais circuits 2027. FAIT 23/11.
- [ ] Écarté : compte à rebours « 103 DAYS » (IndyCar, Formule E). Calendrier provisoire, Caterham = objectif.
- [ ] Écarté : case avec photo du lieu (Formule E, IndyCar). Nous n'avons pas roulé sur ces circuits, la photo serait d'emprunt.
- [ ] Noté : le « Coming soon » franc de Magny-Cours pour son calendrier 2027. Notre « calendrier provisoire » joue ce rôle.

### Idées de la veille 17/11 (angle neuf : LA LÉGENDE PHOTO, comment un site de course nomme ce que montre une image)

Sites REGARDÉS en 1280 et 390 (planches dans le scratchpad du jour) : Magnum, Hodinkee, The Race, Formula 1, Goodwood
GRR, Petrolicious, Motor Sport Magazine, 24h du Mans, McLaren Heritage. Morts ou bloquants : classicdriver.com (403),
motorsportimages.com (403) ; en mobile, Petrolicious et Motor Sport font pendre la capture Playwright (DPR 2).

- [x] **Légende en lisière des photos héritage de pilote.html** (VU chez Motor Sport : crédit vertical contre le bord
      de la photo, `rotate(-90deg)` en absolu). Les deux photos de Patrice (kart 1987, Formule Ford 1988) n'étaient
      pas nommées : on ne savait pas laquelle était laquelle sans lire l'alt. Pourquoi c'est TPRacing : la date EST le
      propos de la section (« Tout a commencé en 1987 »), et l'impression verticale en bord d'image est celle des
      négatifs, la matière argentique du site. FAIT le 17/11 (commit e281600).
- [ ] Noté, non retenu : **la légende en capitales condensées, légende à gauche et crédit à droite** (Le Mans). Notre
      label Bebas est déjà ce registre ; mais le site n'a pas de crédit à poser (règle charte) et ses photos de frise
      ont déjà leur aplat « lieu / date ». À reprendre seulement si une galerie revient.
- [ ] Écarté : **la légende-phrase grise sous l'image** (Magnum, Hodinkee). Registre de magazine, elle ajouterait du
      texte courant gris à des pages qui en ont peu (règle « texte minimal »).
- [ ] Constat : 4 sites sur 9 ne légendent pas du tout. Ne pas légender par principe : seulement ce qu'il faut nommer.

### Idées de la veille 12/11 (angle neuf : LE TEXTE COURANT, comment un site de course met en page ce qu'il raconte)

Méthode : Chrome CDP + Playwright, 1280 et 390, vues calées sur les deux plus longs paragraphes de chaque page (et non
plus à des hauteurs fixes), bandeaux de consentement masqués par CSS, jamais acceptés ; chaque paragraphe mesuré
(police, taille, interligne, graisse, couleur, largeur, signes par ligne). Regardés : charlesleclerc.com,
mclaren.com/racing/heritage, prodrive.com/about-us, leicawelt.com (hors sport, marque forte), rapha.cc/fr/fr/journal,
singervehicledesign.com. Puis nos 5 pages mesurées de la même façon. **Morts ou écartés** : tudorwatch.com (Access
Denied Akamai), hagerty.com/media (403 CloudFront), astonmartinf1.com/en-GB/team (404), sodikart.com/fr (modale réseaux
qui couvre la page), pierregasly.com (boutique, aucun texte), lando.com (Edward Lando, pas le pilote), williamsf1.com/heritage
(rien ne se rend hors défilement réel).

- [x] **Le chapeau, vrai palier entre le titre et le texte courant** (VU chez Charles Leclerc, chapitre « The Driver » :
      le premier paragraphe sous le kicker est en encre pleine à environ 22 px, le texte courant suit à 15 px en colonne
      de 37 signes, soit un écart de 1,5 ; mécanisme : deux classes de paragraphe, aucun effet). **Chez nous** : `.lead`
      valait 1,02 rem en gris, le texte courant 1 rem en gris, donc la même chose à 2 % près, le signal « tout à la même
      échelle » de la liste des gabarits. **Pourquoi c'est TPRacing** : c'est le chapeau de la presse sportive (L'Équipe,
      Autohebdo), et le site cite cette presse dans « Ils parlent de nous » ; le chapeau prend une couleur de la CHARTE
      (marine sur clair, blanc cassé sur sombre) et laisse le gris au seul texte courant. FAIT le 12/11 (voir Journal).
- [ ] **Une colonne étroite accolée à une petite photo d'archive** (VU chez Leclerc : texte courant de 283 px, 37
      signes, à côté d'une vignette plus petite que le bloc de texte ; en 390, la colonne garde une marge droite d'environ
      80 px, le texte ne va jamais bord à bord). Pourquoi c'est TPRacing : la frise de pilote.html (2015, karting, Caterham)
      pourrait porter un récit court par photo. **BLOQUÉ contenu** : ces textes sont personnels, à écrire par Thomas.
- **Écarté : le papier millimétré en fond** (VU chez Leclerc, grille fine grise sous tout le site). Langage étranger (ni
  damier ni grain), et le grain argentique tient déjà la matière.
- **Écarté : le texte très fin blanc sur marine** (VU chez Prodrive : Plus Jakarta Sans graisse 100, 16 px, 65 signes) :
  lisible sur capture seulement en grand, et Inter n'est chargé qu'en 400 et plus. Le **filet court coloré sous chaque
  titre** du même site est une signature de gabarit corporate, écarté aussi.
- **Contre-exemples mesurés** (règle tirée, voir DA) : McLaren Heritage en colonne unique de 81 signes, gris, 18 px (page
  de blog générique) ; Leica, chapeau centré de 87 signes (l'œil perd la ligne suivante) ; Rapha Journal, sérif à 12 px.
  Singer confirme l'inverse utile : texte courant gris minuscule face à un titre condensé géant, le contraste d'échelle
  fait le luxe. **Nos mesures** : texte courant Inter 16 px, interligne 1,75, 36 à 62 signes, sauf le paragraphe des
  origines de pilote.html (73 signes à 1280) et la ligne d'association de contact.html (une seule phrase, sans objet).

### Idées de la veille 08/11 (angle neuf : L'INTERTITRE, comment une section de site de course s'annonce)

Méthode : 9 sites capturés en 1280 et 390 (Chrome CDP + Playwright, 5 vues par site + pied, bandeaux de
consentement masqués par CSS, jamais acceptés ; défilement à la molette quand la bannière verrouille la page).
Regardés : mclaren.com/racing, ferrari.com/formula1, visacashapprb.com, toyotagazooracing.com, m-sport.co.uk,
rapha.cc, kartrepublic.com. Puis notre accueil et notre page pilote capturés titre par titre pour comparer.

- [ ] Écarté : **la numérotation « 01 / WHAT WE DO » de M-Sport** (VU : numéro bleu, slash, capitales
  étendues, colonne de gauche alignée à droite, filet bleu vertical de 2 px, puis chapeau dont la 1re phrase
  est en gras ; 01 à 04 sur la page). C'est exactement le surtitre-rubrique rejeté par Thomas le 09/08. Même
  verdict pour **la barre oblique rouge de Toyota Gazoo Racing** (« / NEWS », « / OUR STORY », « / OFFICIAL SNS »
  en capitales italiques espacées) : une étiquette de rubrique avec un slash devant reste une étiquette.
- [ ] Écarté : **le titre en deux GRAISSES de McLaren** (« UP NEXT » en noir gras / « McLAREN RACING » en gris
  regular, même taille, puis « 2026 » en petit avec le speedmark orange). Nous faisons déjà la même bascule par
  la COULEUR (blanc ou marine puis or), dans une seule graisse de Korataki : une 2e graisse demanderait une
  2e fonte et casserait la règle « le sport auto écrit épais ».
- [ ] Écarté : **l'ellipse tracée à la main autour de « CREATOR PLATFORM »** (VCARB). Langage street et
  graffiti, étranger au vocabulaire maison. Retenu en revanche, et déjà chez nous : leurs titres géants très
  serrés suivis d'un filet gris pleine largeur (« DRIVERS », « SHOP THE CORE COLLECTION ») recoupent nos
  filets de la revue de presse.
- [ ] Recoupement, rien à faire : **le logo dans des brackets d'angle** (VU chez Kart Republic, page d'accueil
  réduite à un splash, logo KR dans un cadre ouvert à 2 coins). Confirme nos brackets.
- [x] **Contre-exemple FAIT le jour même : une police TRÈS large ne tient pas un plancher fixe en mobile.**
  VU chez M-Sport en 390 : leur capitale étendue (de la famille de notre Korataki) garde sa taille desktop,
  « 01 / WHAT WE DO », « 02 / EVALUATION CENTRE », « 03 / CAREERS » et « 04 / NEWS » sortent à droite de
  l'écran, le hero « EXPERT ENGINEERING » aussi. Mesuré chez nous : à 320 px, « Ils parlent de nous » et
  « Ils roulent avec nous » passaient sur 3 lignes, parce que leur `clamp(1.6rem, …)` ne descendait jamais
  sous 25,6 px. Corrigé (commit d0552da) : plancher `min(1.6rem, calc((100vw - 32px) / 13.8))`, la formule
  du 02/11 pour « Le volant se transmet ». 2 lignes de 320 à 430, rien ne change de 390 à 1680.
- [ ] **QUESTION THOMAS : 3 titres trop longs pour un téléphone**, que la taille seule ne sauve pas (la règle
  « 2 lignes maximum » oblige à reformuler, c'est donc à toi) :
  « Envie d'écrire la suite avec nous ? » (accueil) = **4 lignes à 375**, 3 à 390-430 ;
  « Tout a commencé en 1987 » (pilote) = 3 lignes jusqu'à 430 (« TOUT A / COMMENCÉ / EN 1987 ») ;
  « La suite s'écrit maintenant » (pilote) = 3 lignes jusqu'à 375. Pistes, à valider ou remplacer :
  « La suite, avec vous ? », « Né en 1987 » ou « Depuis 1987 », « La suite s'écrit ». Rien publié.
  Sites morts ou bloquants du jour (à ne pas reprendre) : ducati.com/ww/en/racing (403 Akamai « Access Denied »),
  motorsports.porsche.com (bannière de consentement hors DOM, rien d'autre ne s'affiche sans accepter),
  aimeleondore.com (page blanche sous Chrome piloté).

### Idées de la veille 02/11 (angle neuf : LA REVUE DE PRESSE, comment un pilote ou une marque montre ce qu'on écrit sur lui)

Sites REGARDÉS (Playwright + Chrome, 5 à 6 vues au défilement, 1280 et 390 en UA mobile, bandeaux masqués par CSS), planches
dans le scratchpad du jour : theopourchaire.com/actu, charlesleclerc.com/en/news, isackhadjar.com/news, oscarpiastri.com/news,
williamsf1.com/news, astonmartinf1.com/en-GB/news, mory-sacko.com/presse, ressence.eu/press. Morts ou vides pour la capture
(non cités dans les idées) : esteban-ocon.com/news (page jamais rendue), urwerk.com/press (écran noir, rendu client),
pierregasly.com/blogs/news (liste vide), vr46.com (boutique, pas de presse).
- [x] **Chaque ligne de presse datée, la plus récente en tête (FAIT le 02/11, commit a8ce96f).** VU partout : Williams
  (« ARTICLE / 26 OCT 2026 » en petites capitales au-dessus du titre), Aston Martin (colonne étroite « ANNOUNCEMENT /
  27 October 2026 » à gauche, titre à droite), Leclerc (date minuscule au-dessus du titre) ; toutes les listes vont du plus
  récent au plus ancien. Chez nous, la ligne MyCitee était la seule sans date (« Interview vidéo ») et la revue allait
  du plus ancien au plus récent, donc l'actualité la plus fraîche (octobre 2025) arrivait en dernier. Date prise sur la
  page du post (`<time datetime="2025-10-08T17:02:17Z">`), recoupée par le décodage de l'identifiant Instagram. Les trois
  dates sont en `<time datetime>`. Pourquoi c'est TPRacing : une revue de presse est une feuille de temps, la nôtre a
  déjà la colonne de libellés Bebas or et le filet entre lignes, il lui manquait seulement la chronologie.
- Constat qui VALIDE l'existant : mory-sacko.com/presse est la référence de la liste de presse (publication à gauche,
  titre souligné avec flèche, filets fins, numéro « ( 01 ) » calé à droite, 30 lignes). Notre `.revue` a déjà cette
  structure, en plus racé (Bebas or, titre Inter 600, balayage or au survol). À 390, Sacko garde ses 3 colonnes et coupe
  « CHALLENGE / S » et « GEOGRAPHI / C » : notre empilement en une colonne sous 600 px est le bon choix, à garder.
- [ ] Écarté : **la numérotation « ( 01 ) » de Sacko.** Elle dit le volume (30 articles) ; avec 3 lignes elle soulignerait la
  minceur. À rouvrir au-delà de 8 articles.
- [ ] Écarté : **le mot géant « NEWS » en outline italique qui défile** (VU chez Hadjar, bandeau bleu en tête de page). Le
  mot géant outline appartient au vocabulaire maison, mais la refonte v3 validée par Thomas le 23/09 les a tous retirés
  (`.mot-geant` n'est plus posé sur aucune page) : les réintroduire est une décision de DA à lui soumettre, pas une veille.
- [ ] Question pour Thomas : **un kit presse téléchargeable** (VU chez Ressence : chaque nouveauté a ses boutons « Download
  images » et « Download press release »). Pour TPRacing : logos (couleur, blanc), 4 ou 5 photos HD et une fiche d'une
  page, en un zip lié depuis la revue ou la page contact. Utile aux journalistes locaux, mais c'est un contenu à
  valider (photos, texte) : rien préparé tant qu'il n'a pas dit oui.
- Écarté : les cartes photo à titre incrusté de Pourchaire (titre blanc gras posé sur la photo, pagination jaune) : il faudrait
  les photos des articles, qui appartiennent aux journaux.

### Idées de la veille 20/10 (angle neuf : LE CHIFFRE, comment un site de course fait exister ses nombres)

Sites REGARDÉS en Chrome piloté par Playwright (5 vues au défilement progressif, 1280 et 390 en UA mobile, bandeaux
cookies et modales MASQUÉS par CSS, jamais acceptés), captures dans le scratchpad du jour : formula1.com/en/drivers/lando-norris,
carlossainz.es, haasf1team.com, alpinef1.com, mercedesamgf1.com, fernandoalonso.com, lewishamilton.com, marcmarquez93.com, vr46.com.
- [x] **Fiche technique des chiffres de l'Academy (FAIT le 20/10).** VU sur la fiche pilote F1 : les stats ne sont PAS
  géantes, elles sont tabulaires, libellé minuscule gris au-dessus, valeur en display gras, filet fin entre chaque
  ligne ; sur téléphone, libellé à gauche et chiffre calé à droite, comme un écran de chronométrage. VU chez Sainz
  (hero mobile) : « ■ Posición actual / 18.º » et « ■ Próxima carrera / Austin », trois niveaux (puce carrée,
  libellé en mono 14, valeur en titre h4) ; mécanisme lu dans le code : `before:size-[0.56em] before:bg-current` sur
  le libellé, données tirées du CMS Prismic (`info[].subheading / heading`). Chez nous, la bande 170 / 5 / 12 était à
  deux niveaux seulement, tout à la même échelle, et se tassait à 375 px (« H » orphelin, 4 lignes pour le 12).
  Pourquoi c'est TPRacing : une fiche technique est la grammaire même de la voiture visée, et le mini-damier remplace
  la puce carrée de Sainz par le damier du logo.
- [ ] Écarté : **compte à rebours avant le premier meeting** (VU chez Haas : tuiles « 03 00 16 30 DAYS HOURS MINS
  SECS » posées sur la photo de la course suivante, et carrousel des GP avec tracé dans un cercle pointillé). Pourquoi
  pas : la Caterham est un OBJECTIF, pas un acquis (retour de Thomas du 28/09), et le calendrier 2027 est provisoire ;
  un décompte affirmerait les deux. À rouvrir seulement si Thomas est inscrit et le calendrier définitif.
- [ ] Écarté : **bloc d'état « Prochaine course » dans le hero pilote** (Sainz). Même raison, et le hero porte déjà
  « Saison 2027 » + « Pilote 47 ».
- [ ] ~~Idée en réserve~~ ÉCARTÉE le 09/12 (test des 4 questions, question 2 : aucune flèche ni chevron dans le vocabulaire maison, et « 18 entreprises depuis 2022 » est déjà posé au-dessus d'un filet marine) : **la flèche à deux pointes entre un libellé et une année** (VU chez
  Alpine : « OUR PARTNERS ← (filet) → 2026 », filet fin pleine largeur qui relie le titre de section au millésime, Bebas
  condensé). Pourquoi TPRacing possible : « Ils roulent avec nous ←→ depuis 2022 » dirait la fidélité sans phrase. À
  passer au test des 4 questions avant (risque : un filet de plus sur une page qui en a déjà).
- Écarté : le « 93 » incrusté en cartouche penché chez Marquez (« WE ARE 93 GRANDSTAND ») est du texte PEINT dans une
  bannière image, pas un mécanisme web ; et le 47 a déjà sa forme (contour or géant).
- Constat transversal : sur 9 sites, AUCUN ne grossit ses statistiques jusqu'au « chiffre géant ». Le géant sert le
  NUMÉRO d'identité (63, 93, 46), la statistique reste tabulaire. Notre doctrine colle : 47 géant, chiffres en fiche.

### Idées de la veille 09/10 (angle neuf : LE PARCOURS, comment un pilote raconte sa trajectoire)

Sites REGARDÉS en Chrome piloté par Playwright, 1280 (6 vues au défilement, ou 14 vues à la molette pour les sites
à défilement JS) et 390 (6 vues), captures dans le scratchpad du jour : charlesleclerc.com/en/, isackhadjar.com/biography,
landonorris.com, pierregasly.com/pages/about, georgerussell63.com/about. Mort : oscarpiastri.com/about (404, lien de
leur propre accueil). Notre frise de pilote.html recapturée dans les mêmes conditions pour comparer.

- [x] **Matière sur le fond des chapitres.** VU chez Leclerc : tout le chapitre « Beginnings » se pose sur un blanc
      cassé quadrillé de lignes fines LÉGÈREMENT INCLINÉES (papier millimétré cisaillé), si bien que les grands vides
      entre ses photos décalées ne sont jamais du vide plat. Constaté chez nous dans la même capture : les 5 cartes
      collantes de la frise (5 x 170vh, la plus longue zone sombre du site) et l'en-tête « Le parcours » étaient le seul
      marine PLAT du site, sans les pointillés carbone que portent `.section-marine`, le pied de page et la tuile
      Instagram. Pourquoi c'est TPRacing : on ne copie pas la grille de Leclerc, on applique NOTRE trame (pointillés
      carbone, 26 px, alpha .035) là où elle manquait. FAIT le 09/10 (commit ce91110).
- [ ] **QUESTION THOMAS : une phrase à toi pour ouvrir l'étape 2015.** VU chez Leclerc : le chapitre des débuts
      s'ouvre sur une citation d'enfant en grand corps (« Dad, this is what I want to do when I grow up »), puis la
      photo de kart, puis seulement le texte. C'est la transmission père-fils, exactement notre « Le volant se
      transmet ». Si Thomas a une vraie phrase (dite à Patrice après le Volant Bronze 2015, ou un souvenir), elle
      remplacerait « Le Volant Bronze, en août 2015 » comme accroche de la carte. Pourquoi c'est TPRacing : la seule
      voix qu'aucun autre site ne peut avoir. ⏳ Bloqué : texte personnel, ne rien inventer.
- [ ] Noté : **la photo nette au milieu des photos éteintes** (VU chez Norris : les vignettes périphériques en sépia
      désaturé, la photo centrale seule en couleur, légendes « BARCELONA, 2024 » en capitales minuscules en tête de
      photo). Chez nous les deux photos d'une carte de frise sont au même régime ; éteindre la petite donnerait un
      ordre de lecture. Non retenu aujourd'hui : la règle du 10/08 (pas de duotone sur les photos de reportage) et
      l'étalonnage commun du 22/09 s'y opposent, à reposer seulement si Thomas veut un régime « souvenir » pour les
      petites.
- Écartés avec motif : le **défilement vertical converti en horizontal** (Leclerc, Beginnings puis Motorsport en
  travelling latéral) : notre frise empile déjà les cartes au défilement, deux mécaniques sur une même page seraient
  un effet de plus ; les **phrases géantes qui traversent la photo floue** (Leclerc « IT'S THE MIND THAT MAKES THE
  DIFFERENCE ») : slogan anglais, et l'interdit du texte « qui fait IA » (une mention max) ; les **années en bande
  pleine largeur dégradé bleu** (Hadjar « 2024 », « 2019 - 2021 ») : notre année vit déjà sur l'aplat de la carte,
  la redire en bande ferait doublon ; le **parcours en article de blog** (Gasly : titres « 2014 · World Series »
  au point médian, photos toutes au même format, FAQ SEO en pied) et le **mur de texte biographique** (Russell) :
  contre-exemples, c'est le gabarit que notre frise évite.

### Idées de la veille 05/10 bis (angle neuf : LE PARTENAIRE, comment une écurie ou un athlète financé montre ses sponsors)

Relance du run du 02/10 (bloqué par la limite d'usage), exécutée en parallèle du run du jour, d'où deux veilles le
même jour sur deux angles distincts. Sites REGARDÉS en Chrome headless piloté en CDP, 1280 (3 à 5 vues au défilement)
ET 390 émulé (2 à 3 vues) : sainteloc.com (accueil + /partenaires/), manthey-racing.com, team-malizia.com/category/
partners (hors sport auto, voile), teamvismaleaseabike.com/partners/ (hors sport auto, cyclisme), art-grandprix.com,
projet-devenir.com (voile, Violette Dorange). Puis notre bande partenaires capturée de la même façon pour confronter.
Captures : scratchpad de la session 7af3a317, `veille/shots/` et planches `veille/*_planche.png`.

- [x] **RETENU ET FAIT : le mur partenaires perdait un filet à 1280.** VU en confrontant notre capture à celles du jour
      (chez ART et Visma chaque logo a sa case nette) : à 1280, DPR 1 et 2, aucune séparation entre les colonnes 5 et 6,
      MBE et Approtech, AMS Rénov et la boulangerie, Serv'EAU et DMPI semblaient partager une case. Mesuré au pixel
      (balayage des filets #DCE0E8 sur une capture découpée du mur) : 7 filets verticaux sur 8 à 1280, complets à 1366,
      1440 et 1680. Cause prouvée : présent avec `prefers-reduced-motion` (pas d'animation), absent avec. Les cases sont
      animées au défilement (`animation-timeline: view()`), chacune passe sur son propre calque, et à largeur de colonne
      fractionnaire (137,73 px) le fond blanc d'une case recouvre le filet de sa voisine. Correctif : le blanc passe sur
      `.mur`, les cases n'ont plus de fond (aspect final identique). Remesuré en prod : 8 filets verticaux et 4
      horizontaux à 1024 et 1280 (DPR 1 et 2), mobile 390 et 320 sans régression. Pourquoi c'est TPRacing : le mur est
      la seule place du site où chaque partenaire a SA case, deux marques fondues dans une case, c'est un partenaire mal
      traité.
- [ ] **QUESTION THOMAS : nos 18 logos en une seule encre ?** VU : ART (12 logos en gris moyen sur anthracite, sans
      titre de section, juste avant le pied), Saintéloc (gris sur blanc, sous « Partenaires officiels »), Visma (blanc
      sur tuiles noires), Malizia (rangs technique et durabilité en blanc sur noir, rang principal en couleurs). Notre mur
      garde 18 palettes d'origine (bleu GPI, cyan Bobinage, noir Hexagone, rouge DMPI, jaune Midas, rose F3C), la zone la
      plus bariolée du site. MÉCANISME lu après coup : ce n'est PAS un `filter: grayscale()`, les fichiers eux-mêmes sont
      redessinés (Saintéloc `logo-globeair-1.png` : tous les pixels opaques à 160/160/160 ; ART
      `sponsors-artgp-richard-mille.png` : blanc pur 240/240/240 sur transparent, atténué en gris à l'écran). Test :
      (1) code des écuries pro, oui ; (2) une encre marine = charte ; (3) le marine y gagne, 18 palettes en moins ;
      (4) ni matière ni effet, de la discipline. MAIS les logos d'origine ont été validés sur le prototype v3 (23/09) et
      nos partenaires sont des PME locales qui se reconnaissent à leurs couleurs. Rien publié : maquette monochrome
      marine (fichiers redessinés, pas de filtre CSS) à préparer seulement si Thomas veut la voir.
- [ ] Recoupement, rien à faire de plus : **le partenaire montré SUR la machine.** VU chez Manthey (aucune section
      partenaires à l'accueil, les stickers Riedel, Endless, Salomon, KW en gros plan sur l'aile de la 911, BWT sur le
      podium) et Saintéloc (hero = gros plan boueux de l'Audi, TOTAL et Pirelli lisibles). La photo d'en-tête posée ce
      matin sur contact.html (kart de Valence couvert des logos) fait déjà ce geste, et l'item « cartes photo
      partenaires en situation » du backlog en est la suite.
- [ ] **Ce que vit le partenaire, avant ses logos.** VU chez Saintéloc /partenaires/ : la page s'ouvre sur
      « Hospitalities » et « Événementiel » illustrés par de vraies photos d'invités sous la tente et sur le muret des
      stands, les logos ne viennent qu'à la fin. Nos trois arguments (Visibilité contenu, Image et valeurs, Suivi
      transparent) sont du texte seul. ⏳ Bloqué : demande une vraie photo de partenaires venus sur un circuit avec
      TPRacing, s'il en existe une (question au Journal). Pourquoi c'est TPRacing : la preuve par la photo réelle, jamais
      par l'icône.
- Écartés avec motif : les **tuiles égales par rang** (Visma, Malizia : une tuile identique par logo, rangs Title /
  Premium / Official) = l'interdit des cartes toutes identiques, et classer publiquement les partenaires par montant
  n'est pas une décision de la routine (l'ordre actuel vient de Thomas, 23/09) ; le **« Read more » par partenaire**
  (Visma) = une page par partenaire, nouvelle rubrique interdite ; **Projet DeVenir** porte la même palette marine et
  or que nous mais rend générique (texte centré sur aplat, actus en colonne) : contre-exemple, la charte ne suffit pas
  sans la matière.
- Sites à ne pas reprendre : forwardracingteam.com (rendu qui fait expirer le harnais CDP), racing.porsche.com
  (consentement dans un shadow DOM, refus impossible par script, captures couvertes), irondames.ch (regardé, aucun
  partenaire montré, hors angle), violettedorange.com/mes-partenaires (404, redirige vers projet-devenir.com).

### Idées de la veille 05/10 (angle neuf : LA PAGE CONTACT, comment une marque de course ouvre la page où on lui écrit)

Sites REGARDÉS en 1280 (Chrome headless) ET en 390 (Playwright, mobile émulé) : jotasport.com/contact,
unitedautosports.com/contact, kartrepublic.com/contact, caterhamcars.com/en/contact, premaracing.com/contact,
bamfordwatchdepartment.com/pages/contact-us (hors sport auto). Écartés : hitechgp.com (un autre Hitech, société
informatique, faux site), theopourchaire.com/contact et baltic-watches.com/pages/contact (404),
ardenmotorsport.com (ne répond pas), mclaren.com/racing/contact (404), tonykart.com/contacts (404),
locomotive.ca (capture qui ne rend pas sous virtual-time).

- [x] **Une vraie photo de course en tête de la page contact.** VU : 4 sites sur 5 du sport auto (Jota, United
      Autosports, Kart Republic, Caterham) ouvrent leur contact sur une photo de piste, en desktop ET en téléphone ;
      contact.html était la seule page du site sans aucune image (constat déjà noté à l'audit DA du 11/08).
      MÉCANISMES lus après coup : Jota = `background-image` cover + calque couleur de marque en
      `mix-blend-mode: multiply` (duotone rouge fait en CSS) ; Caterham = bandeau très large 1728x240 en
      `background-blend-mode: saturation` sur noir, filet couleur de marque qui s'effile sous la nav et sous le
      bandeau ; United = photo pleine, titre posé dans la photo, en bas à gauche. Pourquoi c'est TPRacing : la page
      qui parle aux partenaires montre le kart de Valence 2022 couvert de LEURS logos (Midas, Combe, Approtech, MBE,
      Ramonage Duclos) ; aucune autre marque ne peut poser cette image. FAIT le 05/10 (voir Journal).
- [ ] Écarté avec motif : le formulaire de contact (United, Caterham, Bamford). Le site n'a aucun backend, un
      formulaire passerait par un service tiers (données personnelles, requête tierce, mentions légales à
      reprendre) pour remplacer un mailto qui marche. Contraire à « site léger, 0 requête tierce ».
- [ ] Écarté avec motif : la carte OpenStreetMap ou Google (Caterham, Hitech). Une association sans local
      ouvert au public n'a pas d'adresse à montrer ; une carte serait un bloc creux (interdit du 03/08).
- [ ] Écarté avec motif : le palmarès en pied de page contact (Jota, « 13 podiums en 13 ans au Mans »). Le geste
      est fort, mais il attend les chiffres validés par Thomas (item « jalons/palmarès » du backlog) ; ne rien
      préparer de creux d'ici là.
- [ ] Noté, non retenu pour l'instant : le filet tricolore de Prema (vert, blanc, rouge) entre partenaires et
      contact. Notre équivalent existe déjà (liseré damier) ; un filet aux couleurs de la charte p25 serait un
      doublon.

### Idées de la veille 27/09 (angle neuf : LA MACHINE, comment un constructeur ou un pilote présente son objet)

Sites REGARDÉS en Chrome headless piloté en CDP, 1280 (4 vues au défilement) et 390 (2 vues), captures dans le
scratchpad du jour (`veille/`) : ginetta.com, ligierautomotive.com, ressencewatches.com (hors sport, marque forte
avec peu de contenu), landonorris.com, singervehicledesign.com. Puis nos pages capturées de la même façon, pour
confronter.

- [x] **RETENU ET FAIT le jour même : le texte du hero pilote ne se pose plus sur la couture de la bande basse.**
      Vu en confrontant nos captures à celles du jour (Singer tranche son propre titre sur téléphone, même famille
      de défaut). La bande « cinéma » basse vaut 11vh, la marge du texte valait 70 px (60 sur téléphone) : les deux
      ne se suivaient pas, donc la ligne « Saison 2027 : Caterham Academy / Pilote 47 » tombait sur la couture
      photo/bande à presque toutes les hauteurs d'écran. Mesuré (haut et bas du 47 contre le haut de la bande) :
      1280x800 à cheval (4 px), 1440x900 coupé en son milieu, 390x844 tranché (14 px au-dessus, 19 en dessous),
      1024x768 et 1280x720 collé à la couture, 1920x1080 à 2 px sous la couture. Correctif : une variable
      `--bande: 11vh` partagée par les bandes et par la marge basse du hero (`calc(var(--bande) + 30px)`, 30 px =
      le pas de la ligne elle-même), en desktop comme sur téléphone, avec retour à 60 px à l'impression (bandes
      masquées). Remesuré à 8 tailles de 320x568 à 1920x1080 : 30 px pile entre la ligne et la couture partout.
      Pourquoi c'est TPRacing : le 47 est le seul numéro de marque du site, il ne peut pas être coupé par un bord.
- [ ] **Signature manuscrite du pilote en or, grand format, sur pilote.html** (vu sur landonorris.com : une section
      entière n'est qu'une signature tracée en accent sur le fond sombre, « Message from Lando », sans autre texte).
      Mécanisme lu après coup : un tracé vectoriel dessiné au défilement. Test : (1) personnel et pilote, oui ;
      (2) un TRAIT or sur marine, dans le vocabulaire ; (3) accent seul sur marine dominant ; (4) matière, c'est une
      vraie écriture. ⏳ Bloquée : demande un scan de la signature de Thomas (feuille blanche, stylo noir épais),
      vectorisation possible ensuite sans rien publier. Place pressentie : juste avant le CTA final de pilote.html.
      Question posée au Journal du 27/09.
- [ ] **Un plan de DÉTAIL de la Caterham, pleine largeur, dans « Le projet Caterham »** (mis en ligne puis RETIRÉ le 28/09 à la demande de Thomas : il n'a pas encore la voiture, ne pas le reproposer avant, voir Journal) (vu sur Singer : après un
      titre et un texte posés côte à côte sur une seule rangée, une photo de l'habitacle seul, sièges, volant, levier,
      qui dit « tout compte » mieux que le texte). Chez nous la voiture n'existe qu'en détourage entier ; le plan
      serré (levier de la boîte en H, volant, arceau) dirait la machine que Thomas prépare. Test : (1) oui, c'est LA
      voiture de la saison ; (2) photo réelle, étalonnage maison ; (3) photo, pas de couleur ajoutée ; (4) matière.
      Non bloquée par Thomas : les photos du test day d'Alès (16/07) sont sur le T7, qui s'est démonté pendant la
      routine du 27/09. À faire un jour A, T7 monté, en respectant le poids (image calibrée sur sa taille mesurée).
- Confirmations (rien à faire, mais chacune durcit une règle de la DA) : **Ginetta coupe ses cartes de voitures sur
  les DEUX coins de nos biseaux** (haut-droit et bas-gauche), le biseau est donc un vrai code du sport auto et pas
  une invention maison ; **Ressence** agrandit le motif de son propre cadran en fond clair derrière la montre, comme
  notre emblème TP en trame derrière la Caterham (le fond est le graphisme de l'OBJET, jamais une texture prise
  ailleurs) ; **Lando Norris** date chaque photo d'une ligne « LIEU, ANNÉE » en petit, ce que fait déjà `.lieu` dans
  la frise de pilote.html ; **Ligier** aligne six tuiles identiques qui portent toutes le même surtitre
  « ACTUALITÉS », contre-exemple exact de la règle du 09/08 ; **Singer** titre en capitales ultra condensées et
  maigres, le registre fin que Thomas a rejeté le 08/08.
- Écartés avec motif : l'**encoche en chevron du filet de nav sous le logo** (Ginetta) : notre barre est une plaque
  blanche et non un filet, et le chevron n'appartient pas au vocabulaire maison (entrée du 11/08) ; la **trame de
  lignes horizontales sur la vidéo** (Ligier) : c'est le langage de l'écran TV, pas notre grain argentique ; l'**index
  « 01 / G56 » d'un carrousel à filet actif** (Ginetta) : le site n'a pas de carrousel, et le rail de pilote.html
  fait déjà la même chose (filet rouge actif + année).

### Idées de la veille 21/09 (angle neuf : LE GESTE, ce qui se passe entre le survol et le clic)

Sites REGARDÉS (Chrome headless piloté au protocole DevTools, survol et pression envoyés en
vrais événements souris, capturés en 3 états — repos / survol / pressé — avant toute lecture
de code) : **mclaren.com/racing**, **redbullracing.com**, **astonmartinf1.com**,
**kosmickart.com**, plus **patek.com** et **aimeleondore.com** (bloqués par une passerelle
région/cookies avant le contenu réel, comptés pour ce qu'ils ont montré quand même). Angle
choisi parce que 8 jours de veille avaient benchmarké des blocs entiers (en-têtes, clôtures,
matière photo, cartes) mais jamais l'instant précis où un visiteur interagit avec un bouton.

Ce qui a été VU, mesuré au pixel plutôt que jugé à l'œil :
- **Red Bull Racing** : la pilule pleine « Read Story » fonce de 9 % au survol (225,50,95 →
  205,50,91) et la pression n'ajoute rien de plus — deux états, un seul verbe (foncer).
- **McLaren Racing** : le bouton biseauté « suivant » du carrousel, plein orange au repos,
  devient un CONTOUR au survol (fond transparent, filet or, petit trait diagonal au coin).
  L'aplat n'existe que pour UN écran à la fois, jamais répété.
- **Aston Martin F1** : lien texte, pas de bouton. La flèche accent est verte (couleur de
  marque) au repos, blanche comme le texte au survol, et elle GLISSE de quelques pixels dans
  le sens qu'elle indique déjà. L'accent ne s'allume pas, il avance.
- Hors sujet du jour, noté pour une veille future : le hero d'astonmartinf1.com traite chaque
  photo de course comme un TABLEAU PEINT dans un cadre en bois, plusieurs cadres à des échelles
  et des angles différents formant un mur de galerie, desktop et mobile.
- kosmickart.com en contre-exemple : bouton « Leggi » parallélogramme incliné italique
  magenta, exactement le gabarit « racing générique » que nos carrés biseautés à coins droits
  évitent.

Retenu et FAIT le jour même (voir Journal du 21/09) :
- [x] La flèche ↗ des cartes de presse (`.presse-carte .lire`, `.lire-duo`, section « Ils
      parlent de nous » de l'accueil) glisse de 3 px en diagonale au survol, dans le sens
      qu'elle indique déjà — mécanisme d'Aston Martin, actionnable sans contenu de Thomas,
      hors de la section Instagram interdite à cette routine.

Écarté avec motif, à ne pas retenter :
- Le mécanisme McLaren (surface pleine → contour au survol) appliqué à `nav .nav-cta`
  (« Devenir partenaire ») : c'est le seul bouton du site où un aplat or plein est AUTORISÉ en
  permanence (règle du 18/08) ; le vider au survol retire la seule chose qui le distingue des
  autres liens. La recette est juste ailleurs (un carrousel, un écran à la fois), fausse ici.

Reporté au backlog, non implémenté aujourd'hui (nécessite un jour de design à froid pour
choisir où) :
- [x] [FAIT 19/11 : flèche `.fl` ajoutée aux 3 liens externes qui ne l'avaient pas, voir Journal] Étendre le glissé de flèche du 21/09 aux autres flèches externes du site si l'inventaire
      en révèle d'autres hors de la zone interdite (à vérifier : liens LinkedIn/email de
      contact.html, CTA partenaires).

### Idées du benchmark 18/07 (fan-out 4 agents : équipes F1, sites de pilotes, Awwwards, conversion sponsors)
- [x] Transitions de page en volet diagonal (View Transitions cross-document, logo morphé entre pages)
- [x] 404 « lights out » : test de réaction façon départ F1 (5 feux, jump start, verdicts)
- [x] Marquee asservi à la vitesse de scroll (inertie + cisaillement, pause au survol conservée)
- [x] ~~Rubrique « Réflexes » : le jeu de départ promu en vraie page jeu.html + carte d'appel sur l'accueil (21/07)~~
      ANNULÉ par Thomas le 25/07 (« ça en fait trop ») : page retirée, le jeu reste sur la 404 uniquement
- [ ] Bloc « Prochaine course » : countdown + tracé du circuit (comète de l'intro) + contexte perso + « présenté par [partenaire] » — ATTEND dates/circuits de Thomas
      (enrichi par la veille du 26/07 : accordéons natifs details qui replient la trace via :has() comme audif1.com ;
      micro-stats du tracé longueur/virages comme ironlynx.com ; une phrase d'analyse pilotage par circuit comme cadillacf1team.com)
- [ ] Bande « La saison » : cartes des manches avec résultats (P3…) et prochaine manche en or — ATTEND calendrier/résultats de Thomas
- [ ] Paliers de partenariat chiffrés + PDF dossier téléchargeable + CTA mailto pré-rempli — ATTEND montants validés par Thomas et Patrice
- [ ] Mur partenaires narratif : cartes d'activation + 2-3 citations de partenaires actuels — ATTEND citations à recueillir
- [ ] Signature manuscrite de Thomas vectorisée, tracée au scroll + rituel de clôture « Le volant se transmet » sur les 4 pages — ATTEND un scan de sa signature
- [ ] « Casques & machines » : hall of fame duotone → couleur révélée en balayage damier — ATTEND choix des objets/photos par saison
- [ ] pilote.html en deux actes (rapide « Le pilote » / intime « Au-delà du volant ») — ATTEND anecdotes de Thomas (dans ses mots)

### Idées de la veille 21/07 (workflow 6 angles : écuries, pilotes/karting, studios primés, tendances 2026, plateforme web, sport hors auto — 42 collectées, 8 retenues)
Section RÉCUPÉRÉE le 27/07 : elle était restée non commitée sur le T7 depuis le run du 21/07 (annotations entre crochets = ce qui a évolué depuis).
- [x] ~~« Teste tes réflexes » : le jeu de départ promu de la 404 en vraie rubrique jeu.html + carte d'appel accueil (Williams F1, rubrique PLAY de premier niveau — williamsf1.com) — FAIT 21/07~~ [ANNULÉ par Thomas le 25/07, page retirée]
- [ ] Frise typographique « Ils ont commencé en kart » (Senna, Prost, Schumacher, Alonso, Hamilton, Verstappen, Leclerc… puis « n°47, la suite s'écrit ») — CRG « la fabbrica dei campioni » (kartcrg.com) ; faits publics, zéro photo [contenu engageant → à VALIDER avant publication]
- [ ] Ligne de trajectoire or dessinée au scroll reliant disciplines et jalons de la filière (path SVG + animation-timeline: view(), zéro JS, fallback statique @supports/reduced-motion) — scroll-driven-animations.style + tuukkataponen.com
- [ ] Plaque signalétique pilote façon plaque d'homologation CIK-FIA (rivets et filets or, champs Bebas gravés ; UNIQUEMENT infos déjà publiées) — oscarpiastri.com transposé à l'esthétique karting
- [ ] « L'équipe derrière le 47 » : grille de cartes rôles/noms, place de figure fondatrice au père — tuukkataponen.com (page Taustatiimi) — ATTEND noms et rôles validés par Thomas
- [ ] Contact en 3 portes PARTENARIAT / PRESSE / COMMUNAUTÉ (mailto pré-remplis) + email cliquer-copier flash « COPIÉ » — premaracing.com + Podium/studio San Rita (Awwwards SOTD 27/06/2026) [recoupe « contact 2 canaux » de la veille 26/07 : fusionner au moment de faire]
  [09/12 : la moitié « cliquer-copier » est FAITE (commit e6a0d67) : bouton « Copier l'adresse » sous l'email de contact.html, caché sans JS ni presse-papiers, carré biseauté or au repos, pastille damier + « Adresse copiée » 2,6 s, annonce `role=status` ; repli mailto si l'écriture échoue. Les 3 portes avec mailto pré-remplis restent à décider avec Thomas (objets des mails).]
- [ ] Galerie en planche-contact argentique 35 mm (bandes perforées SVG, numéros de vue « TP-47 / 03A », ±0,5° de rotation) — tendance « Imperfection is in » (lummi.ai/blog/2026-design-trend) ; prolonge le grain + récit héritage
- [ ] T et P révélés en contour or dans un intertitre plein (« TRANSMETTRE LA PASSION ») ± manifeste 3 piliers — Team WRT « WE ARE A TEAM » (w-racingteam.com) + G2/100 Thieves ; vérifier la zone de protection T-P de la charte
- [ ] Micro-tâches (trop petites pour une journée, à glisser dans un prochain chantier) : ~~text-wrap balance/pretty~~ [FAIT 26/07] ; ~~Speculation Rules~~ [FAIT 26/07] ; popover natif ancré sur les logos partenaires [repris au backlog 26/07] ; ~~morph View Transition intra-page de la lightbox~~ [FAIT 05/08] ; ~~accordéon details/summary stylé pour mentions légales~~ [ÉCARTÉ 22/11 : 7 sections courtes, replier le texte légal gênerait la lecture et la recherche Ctrl+F, aucun gain] ; microcopie « voix radio d'écurie »

### Idées de la veille 26/07 (workflow 5 éclaireurs : écuries hors F1 vues, pilotes pros, sites primés, tendances 2026, plateforme web — chaque source fetchée avant citation)

Actionnables sans contenu de Thomas :
- [x] Navigation instantanée : Speculation Rules (pré-rendu des pages internes au survol, 5 pages) + calage typo
      text-wrap: balance (titres) / pretty (paragraphes) — sources : developer.chrome.com/docs/web-platform/prerender-pages,
      developer.mozilla.org (Speculation_Rules_API), webkit.org/blog/16547 ; idée convergente de 3 terrains sur 5 (fait 26/07)
- [x] Scroll-driven animations CSS : dérive lente des mots géants outline via animation-timeline: view() + migration de la
      ligne de course en scroll(root) pur CSS (le JS devient repli) — sources : MDN Scroll-driven_animations,
      scroll-driven-animations.style (showcase Chrome DevRel), cydstumpel.nl ; @supports + reduced-motion en place (fait 27/07)
- [x] Mot géant outline→rempli au fil du scroll (UN seul par page : le principe charte « plein vs contour » animé, texte réel
      dans le DOM) — source : studiomeyer.io/en/blog/kinetische-typografie (règles kinetic typo 2026)
      FAIT 03/08 sur le 47 de l'accueil et celui de pilote.html (le mot « Presse » reste en contour : un seul par page)
- [x] ~~@starting-style : fondu de FERMETURE de la lightbox galerie~~ — vérifié le 27/07 : la fermeture FOND DÉJÀ
      (transition opacity/visibility .3s dans les deux sens), l'hypothèse « fermeture sèche » de la veille était fausse ;
      @starting-style reste utile pour de futurs popovers — source : MDN @starting-style (Baseline 2024)
- [x] Popovers partenaires ancrés (attribut popover + CSS anchor positioning, zéro JS) sur la bande défilante : mini-carte
      marine/filet or par logo (nom, statut, lien), marquee en pause via :has(:popover-open), accessible clavier/mobile là où
      le survol seul ne l'est pas — sources : nexgismo.com (anchor positioning 2026), caniuse (Chrome 125+/Safari 26+/
      Firefox 147+) → @supports requis, fallback = lien direct actuel
      CADUC 29/11 : la bande défilante n'existe plus depuis la v3. Sur le mur statique, chaque case porte déjà son nom accessible et son lien direct ; une mini-carte au survol redirait le logo sans rien ajouter (test DA : effet, pas matière). Rouvrir seulement si les cartes d'activation (item « Mur partenaires narratif ») arrivent.
- [x] ~~corner-shape: bevel en @supports : la version NATIVE des coins biseautés maison (aujourd'hui en clip-path qui rogne
      outline et ombres) sur cartes/boutons/badges — source : smashingmagazine.com/2026/03 (corner-shape, Chrome 139+)~~
      ÉCARTÉ le 18/08 sur données, pas sur impression : browser-compat-data de MDN (fichier css/properties/corner-shape.json
      lu ce jour) donne Chrome et Edge 139+, **Firefox `false`, Safari `false`, donc iOS `false`**. Un signe de DA que
      l'iPhone ne verrait pas n'est pas un signe de DA. Le biseau maison reste en clip-path, avec sa contrainte connue
      (il rogne outline et ombre portée ; drop-shadow en filtre est le contournement si le besoin revient). À rouvrir
      seulement si WebKit implémente.
- [x] View Transitions directionnelles : type « retour » posé dans pageswap/pagereveal quand on remonte l'arborescence
      (le volet diagonal s'inverse) + morph galerie→lightbox en same-document (la micro-tâche du 21/07, faite dans le
      même chantier) — source : developer.chrome.com/blog/view-transitions-in-2025 (Firefox 144 = same-document Baseline,
      SANS les types → enhancement) — FAIT 05/08
- [x] ~~Séparateurs SVG dans le marquee~~ SANS OBJET le 11/11 (aucun `.marquee` posé depuis la v3) : glyphe or trait fin (damier/chevron) entre les mots, façon signalétique de bord de
      piste — source : trionn.com (croix SVG inline entre les .marquee-text-item, vérifié dans le HTML)
- [ ] Labels Bebas « décodés » façon écran de chronométrage au premier reveal (~400 ms, cycle A-Z/0-9, JAMAIS sur les titres
      Korataki, coupé en reduced-motion) — source : cadillacf1team.com (composant ScrambleText, vérifié dans le HTML)
- [ ] Overlay de barres skewées (même angle que le marquee, 1 barre or d'accent) pour l'ouverture lightbox/menu mobile —
      source : charlesleclerc.com (Awwwards SOTD 24/04/2025 : 320 barres .rectangle--skew en stagger, vérifié dans le HTML)
- [x] /llms.txt à la racine (H1 + résumé + liens décrits des 5 pages, spec llmstxt.org) : la couche « lisibilité IA » qui
      alimente les réponses ChatGPT/Perplexity/AI Overviews quand un sponsor cherche TPRacing — sources : llmstxt.org,
      studiomeyer.io/en/blog/webdesign-trends-2026-reality-check (fait 31/07)
- [x] Graphe de données structurées relié (idée ajoutée le 31/07, faite le jour même dans le même chantier) : entité
      WebSite rattachée à l'association par @id partagés, fils d'ariane sur les 3 pages secondaires, JSON-LD enfin
      présent sur la page légale, lastmod du sitemap rafraîchis (ils dataient du 21/07 alors que les pages avaient
      changé le 27)

À valider ou en attente de contenu :
- [ ] Section « fronts » Karting / Simracing / Caterham : 3 cartes égales, chacune avec son état et sa prochaine échéance
      (répond au principe « ne pas enfermer TPRacing dans une case ») — sources : dorianepin.com (« Quatre fronts »),
      unitedautosports.com (la next race DE CHAQUE programme dans sa carte) — ATTEND validation du découpage + échéances
- [ ] Déclinaison micro du numéro : chips « N.47 » Bebas contour or en tête des blocs de pilote.html, le 47 traité en marque
      nommée — sources : pierregasly.com (« 10 CREW »), emilien-denner.com (monogramme ED21) — ATTEND accord (marque)
- [ ] Contact à deux canaux (Partenariats / Médias-presse) + kit presse statique (logo, 3-4 photos HD, bio courte, fiche 47)
      — source : theopourchaire.com (contact pilote + agence séparés) — ATTEND décision + contenus
- [ ] Cartes photo « partenaires en situation » (crops des stickers sur kart/combinaison/casque) en complément du mur des
      logos (requalifié 29/11 : « bande » → mur v3) — source : audif1.com (alt « Sidepod of the R26 with the main sponsor logo… ») — ATTEND choix de photos nettes
- [ ] Icônes animées « direction de course » (rampe de feux en séparateur, damier, feu vert) en SVG+CSS maison, fil rouge
      avec le jeu de la 404 — source : williamsf1.com (bibliothèque de 28 Lottie race-control) — À DOSER, sobriété d'abord
Écartés en connaissance de cause : passeport de fan gamifié d'alexalbon.com (contraire au « ça en fait trop » du 25/07),
chrono de tour fictif dans l'intro (chiffre inventé), section inversée fond or de collabcapitolium.fr (bascule de DA à ne pas
tenter sans accord), glassmorphism/Y2K/maximalisme (hors charte, cf. reality-check StudioMeyer).

### Idées de la veille 03/08 (angles neufs : filière karting, ingénierie issue de la F1, sport primé, socle navigateur — chaque source ouverte et vérifiée)

Actionnables sans contenu de Thomas :
- [x] Le 47 se remplit d'or au fil de la lecture (fait le jour même, voir Journal du 03/08) — sources :
      studiomeyer.io/en/blog/webdesign-trends-2026-reality-check (la typo cinétique « a surpromis » : à réserver au hero
      ou à une transition de section, jamais généralisée) et elements.envato.com/learn/web-design-trends (le texte
      surdimensionné devient élément de mise en page, pas simple contenu)
- [x] Popovers partenaires ancrés : l'item de la veille du 26/07 change de statut. **CSS anchor positioning est passé
      Baseline en 2026 et caniuse le donne à 81,67 % (Chrome 125+, Safari 26, Firefox 147, Android 150)** — il reste un
      enrichissement sous @supports, mais ce n'est plus une pièce exotique — source : caniuse.com/css-anchor-positioning
      CADUC 29/11 : même motif que l'item du 26/07 ci-dessus (plus de bande, mur statique).
- [ ] `:open` (Baseline mai 2026) : styler les états ouvert/fermé de `details` et `dialog` sans classe JS — utile le jour
      où l'accordéon des mentions légales et la lightbox passeront en éléments natifs — source : web.dev/blog/baseline-digest-may-2026
- [ ] Requêtes de style de conteneur (Baseline mai 2026) : piloter les variantes claires/marine des cartes par une
      propriété personnalisée portée par la section plutôt que par des sélecteurs `.section-marine .x` en cascade —
      dette technique, zéro effet visible, gros gain de maintenance — source : web.dev/blog/baseline-digest-may-2026
- [ ] `shape()` (Baseline 2026) : successeur lisible de `clip-path: polygon()` pour les biseaux maison ; à instruire en
      même temps que `corner-shape`, la même famille de problèmes (le clip actuel rogne outline et ombres) —
      source : web.dev/baseline/2026
- [x] [FAIT 19/11 : « 05 » rapports, zéro en retrait] Chiffres à zéro de tête façon plaque de châssis (« 05 décennies ») sur la bande de chiffres animée : le zéro
      transforme un compteur en donnée d'ingénieur, très proche de l'esprit Bebas de la charte —
      source : williamsgptech.com (« 05 Decades of motorsport engineering pedigree »)

À valider ou en attente de contenu :
- [ ] « Pourquoi nous soutenir » en 4 arguments courts, juste avant le bandeau partenaire — source : williamsgptech.com
      (bloc « Why work with us ») — ATTEND l'accord de Thomas sur les 4 arguments
- [ ] Héritage chiffré en une ligne (deux générations, première licence 1987) plutôt qu'en paragraphe —
      source : williamsgptech.com (l'héritage sert de socle de crédibilité, pas d'anecdote) — ATTEND validation du chiffre

Écartés en connaissance de cause :
- Grilles cassées / anti-grille (elements.envato.com) : la charte TPRacing est une charte de rigueur et d'alignements,
  la casser serait adapter la marque à la tendance et non l'inverse.
- Compteurs de résultats globaux (« races / wins / podiums / poles ») : hrtdriver.com, équipe de karting, les affiche
  tous à 0 pour la saison en cours, et le bloc se retourne contre l'équipe. Tant que Thomas n'a pas fourni de chiffres,
  ne rien créer de vide ; sodikart.com fait la démonstration inverse en prouvant par le fil d'actualités des résultats.
- Typographie cinétique généralisée : écartée par le reality-check à six mois (accessibilité, indexation, décalages
  de mise en page qui abîment les Core Web Vitals). D'où la règle d'un seul mot rempli par page.

Sites morts ou trompeurs, à ne pas reprendre dans une prochaine veille : teamduqueine.com, akkodis-asp.com et
tds-racing.com ne répondent plus ; signatech.fr n'est PAS l'écurie mais une entreprise de signalétique du Loiret.
Ajoutés le 27/09 : rimac-automobili.com (rendu client, page vide, bloque le harnais), pragacars.com (connexion
réinitialisée), radical-sportscars.com et radicalsportscars.com (DNS introuvable), brabham.com (certificat invalide).
Ajoutés le 20/10 : fiawec.com (page blanche sous Chrome piloté, rendu client), tagheuer.com (403 Akamai
« Access Denied »), imsa.com (403), otkkart.com (pas de réponse), danielricciardo.com (404).

### Idées de la veille 10/08 (angles neufs : héritage, endurance, rallye, karting industriel, marque hors sport auto, studio primé : sites REGARDÉS, pas lus)

Méthode du jour : 6 sites ouverts et capturés dans le Chrome connecté (haut de page + section de contenu),
chaque capture relue avant d'écrire, le code seulement ensuite. Les captures parlent d'espace et de matière,
pas de composants : c'est ce qui a fait trouver le défaut corrigé le jour même.

Actionnables sans contenu de Thomas :
- [x] **Le pas vertical est une règle, pas un réglage** : la bande de logos partenaires et le bandeau CTA
      « Envie d'écrire la suite avec nous ? » se touchaient à 0 px sur l'accueil, si bien que les tuiles
      blanches paraissaient coupées par l'aplat marine. Vu en regardant goodwood.com/motorsport (une bande
      vide d'environ 150 px avant chaque titre de section, la respiration fait partie de la composition) et
      baltic-watches.com (un vide franc entre le carrousel de collections et la photo suivante). Mesuré
      ensuite dans le site : `.trust` porte `margin: 66px auto 0`, `.part-cta` portait `margin: 0 auto`.
      Corrigé le jour même (66 px, le pas de la section elle-même). Pourquoi c'est TPRacing : la DA se dit
      « tendue, pas flottante », et une composition tendue suppose des intervalles tenus, pas des blocs collés.
- [x] **Rail de position sous une rangée qui déborde** : baltic-watches.com pose sous son carrousel un filet
      d'un pixel sur toute la largeur du contenu, avec un segment plus épais et plus sombre qui indique la
      position et l'étendue visible ; la 3e carte est volontairement coupée par le bord de l'écran pour dire
      « il y en a d'autres ». Mécanisme : un rail statique + un segment en `transform: translateX()` piloté
      par le défilement du conteneur. Pourquoi c'est TPRacing : la ligne de course de progression sous la nav
      est déjà exactement ce langage, un rail de bande partenaires en serait la déclinaison locale et rendrait
      lisible le fait que la bande contient 18 logos et pas 6. À doser : la bande défile toute seule, un
      indicateur de position sur un ruban infini peut être plus bavard qu'utile.
      CADUC 29/11 : le mur v3 montre les 18 logos d'un coup sans défilement, il n'y a plus de rangée qui déborde à signaler.
- [x] **En-tête de section « titre à gauche, signature à droite, filet sous la ligne »** : birelart.com pose
      « MISSION AND VALUES » en très grandes capitales à gauche, la marque en petit et une phrase courte à
      droite, et un filet fin sur toute la largeur juste dessous. Pourquoi c'est TPRacing : le site a déjà la
      signature filet + emblème or en pied de page (reprise des pages de la charte) ; la remonter au niveau
      d'une section serait du vocabulaire maison, pas un emprunt. À n'essayer que sur UNE section, la veille
      du 09/08 ayant montré qu'un ornement posé partout redevient un gabarit.
      FAIT le 13/09 sur « Ils nous font confiance », la section choisie par la mesure et non par le goût :
      c'était le SEUL titre de section centré du site (7 h2 sur 8 posés à x=76 sur l'accueil). Pas de texte
      à droite du titre, faute d'un fait publiable à y mettre : le filet tient seul la fin de ligne, et il
      passe de lui-même sous le titre quand la place manque (voir Journal).

Observé, gardé comme règle plutôt que comme chantier (voir DA-TPRACING.md) :
- Le surtitre qui survit à l'élagage du 09/08 a une forme précise, et deux sites la donnent : goodwood.com
  écrit « OUR » puis « FLAGSHIP EVENTS », « EXPLORE » puis « ALL THINGS MOTORSPORT », « THE » puis
  « DRIVING EXPERIENCES ». La petite ligne n'est jamais une rubrique, c'est le DÉBUT DE LA PHRASE que le
  titre finit ; baltic-watches.com écrit « AQUASCAPHE MK2 COLLECTION » au-dessus de « NOW WITH A DATE », où
  la petite ligne porte le RÉFÉRENT sans lequel le titre ne veut rien dire. Détail de mise en page relevé :
  le filet qui accompagne le mot change de place avec l'alignement (des deux côtés quand c'est centré, à
  droite seulement quand c'est aligné à gauche).
- Contraste dominant/accent tenu par la photo : jotasport.com pousse la photo de garage jusqu'au quasi-noir
  et ne laisse qu'un seul objet saturé à l'écran (l'écusson jaune Hertz), les deux logos partenaires étant
  séparés par un simple filet vertical. C'est le ratio marine/or de TPRacing obtenu par l'image et non par
  des aplats.

Écartés en connaissance de cause :
- Duotone généralisé sur les photos de reportage : mesure faite ce jour sur les 12 photos publiées, la
  saturation moyenne des photos de galerie va de 0,07 à 0,23 et celle de `feed-racing.webp` monte à 0,37
  avec 65 % de pixels dans le vert de l'herbe. La tentation était de « rattraper » cette photo. Refusé :
  le site publie ses photos de reportage quasi naturelles (galerie comprise) et réserve le duotone aux
  montages de marque (teaser pilote, cartes OG, collage origines). Corriger une seule photo aurait cassé
  la règle réelle au nom d'une règle mal écrite dans DA-TPRACING.md, qui est corrigé à la place.
- petrolicious.com : bel étalonnage ambré et sceau circulaire posé sur la photo de hero, mais le sceau
  rond n'est pas du vocabulaire TPRacing (l'emblème TP et le damier tiennent déjà ce rôle) et la grille
  de films assume des mondes colorimétriques tous différents, ce que la charte interdit.
- m-sport.co.uk sert de CONTRE-EXEMPLE utile et rien d'autre : mosaïque de tuiles rectangulaires plates,
  plaques marine avec un mot centré, grille sociale qui laisse des trous, zéro texture. Une écurie WRT
  officielle Ford fait exactement ce que la DA appelle « template ». À citer quand une idée de plaque
  plate reviendra. Sa grille sociale à trous confirme aussi le correctif du 25/07 (la tuile « Tout voir »
  étirée en bandeau quand elle ouvre une rangée).

Sites non capturables, à ne pas retenter à l'aveugle : noth.in (Awwwards SOTD, rendu WebGL : la page
reste noire dans un onglet non visible, le préchargeur ne finit jamais faute de `requestAnimationFrame`).

### Idées de la veille 16/08 (angle : la série que Thomas vise, et comment un site dit ce qu'il est SANS survol)

Sites REGARDÉS : caterhamcars.com (accueil + /fr/sport-automobile, desktop 1280 et mobile 390),
lemansclassic.com (desktop), mygale.fr qui redirige sur ligier-automotive (desktop), rapha.cc (desktop),
sodikart.com et gp-elite.com en contre-exemples. Angle choisi parce que le programme Caterham est
l'objectif affiché sur les trois pages du site : autant regarder d'abord la maison qui organise
le championnat.

Actionnables sans contenu de Thomas :
- [x] **Les trois cartes disciplines de l'accueil ne disaient plus rien au repos.** Vu sur
      caterhamcars.com/fr/sport-automobile, bloc « NOS CHAMPIONNATS EN UN COUP D'OEIL » : trois cartes
      où TOUT ce qui distingue un championnat d'un autre (niveau, courses, tours, nombre de pilotes)
      est écrit en permanence, en paires étiquette/valeur séparées de filets fins, le niveau étant porté
      par un `<progress value max>` natif ; rien n'attend le survol. En rentrant sur l'accueil TPRacing
      avec cet œil : la seule ligne factuelle des cartes (« National / X30 Senior », « iRacing /
      entraînement hebdo », « FEED Racing France / Magny-Cours 2024 ») était posée en
      `transform: translateY(101%)` et ne remontait qu'au `:hover` — et comme aucune carte ne contient
      d'élément focusable, le `:focus-within` de secours ne pouvait jamais se déclencher. Au repos, au
      clavier, ou sur un desktop sans souris, les trois cartes étaient interchangeables : photo, badge,
      titre, paragraphe. Le mobile, lui, affichait la ligne en permanence depuis le 18/07 : c'était donc
      le DESKTOP qui faisait exception. Rendue permanente le 16/08, avec le voile recalibré (voir Journal).
      Pourquoi c'est TPRacing : la ligne est déjà du vocabulaire maison (Bebas or, slash graphique) et
      elle porte les seuls faits vérifiables de la section.
- [ ] **Bandeau « prochaine échéance » collé sous la nav** : lemansclassic.com écrit « PROCHAINE ÉDITION
      1-4 JUILLET 2027 ! SAVE THE DATE » dans une bande fine accrochée sous la barre de navigation, pas
      dans une section. Pourquoi c'est TPRacing : c'est la version SOBRE du bloc « Prochaine course » du
      backlog, qui attend depuis le 18/07 des dates que Thomas n'a pas données — une bande de trois mots
      coûte une ligne de HTML et ne crée pas de rubrique. ATTEND une date réelle (interdit des blocs vides).
- [ ] **Un seul chiffre géant, souligné d'un filet d'accent court** : le hero de lemansclassic.com après
      l'événement n'est pas un carrousel, c'est un merci et « 159 853 SPECTATEURS » en très grand, avec un
      filet magenta sous le nombre seul, décalé à gauche. Pourquoi c'est TPRacing : « un élément
      volontairement trop grand par écran » est déjà la règle maison, et le filet or existe en pied de page.
      ATTEND un chiffre réel de Thomas — sans quoi c'est le compteur vide interdit depuis le 03/08.
- [ ] **Hero par la matière plutôt que par la silhouette** : l'accueil de caterhamcars.com n'ouvre pas sur
      une voiture entière mais sur un macro du tableau de bord (tissage carbone, interrupteurs à arceau,
      compte-tours), la voiture n'étant jamais montrée en entier au-dessus de la ligne de flottaison.
      Pourquoi c'est TPRacing : la DA dit « ajouter de la matière », et le site possède des macros
      possibles (volant, stickers partenaires, casque, damier réel). À instruire pour un visuel secondaire,
      PAS pour remplacer le hero validé par Thomas.

Écartés en connaissance de cause :
- Le liseré d'accent au repos sur l'arête des trois cartes disciplines (chez Caterham : une barre lime en
  dégradé, transparente à gauche, pleine à droite, sur le bord HAUT de la photo de chaque carte). Le liseré
  or sur l'arête est pourtant du vocabulaire maison. Refusé quand même : posé à l'identique sur trois cartes
  voisines, un ornement redevient la signature d'un gabarit (leçon du 09/08 sur la pastille damier). Le
  besoin réel de ces cartes était l'information, pas un troisième signe doré.
- Le `<progress>` de niveau : mécanisme excellent (natif, annoncé par les lecteurs d'écran, zéro JS) mais
  TPRacing n'a aucune donnée réelle à y mettre, et une jauge inventée serait exactement le compteur vide
  refusé le 03/08. À garder en réserve le jour où Thomas fournira une échelle vraie.
- rapha.cc n'a rien donné ce jour-là : le site était en mode soldes, hero occupé par « JUSQU'À -50 % »
  posé sans voile sur une photo claire, texte à peine lisible. Seul détail noté : la photo du hero est un
  bloc à marges, pas un plein cadre, et un filet fin d'un pixel sépare le hero de la section suivante.

Contre-exemples et sites à ne pas retenter à l'aveugle :
- sodikart.com ouvre sur un écran noir de chargement PUIS une modale « Réseaux sociaux de Sodikart »
  posée sur du vide : en capture, le site n'existe pas. La modale d'accueil est l'anti-hero.
- 24h-lemans.com, mygale.fr, gp-elite.com : trop lourds pour Chrome headless (aucune capture rendue en
  plusieurs minutes), passer par le Chrome piloté. ompracing.com et kartcom.com répondent 403 aux robots.
- Note d'outillage : le neutraliseur `*{visibility:visible}` utilisé pour capturer un onglet non visible
  OUVRE aussi tous les méga-menus (gp-elite.com est devenu illisible). Le filtrer sur les conteneurs de
  contenu, ou masquer `[class*=dropdown],[class*=submenu]` juste après.

### Idées de la veille 19/08 (angle neuf : la MATIÈRE PHOTOGRAPHIQUE, comment un site fait exister ses images)

Sites REGARDÉS (captures pilotées par le protocole DevTools, desktop 1280 et mobile 390, chaque capture
relue avant d'écrire) : **spa-francorchamps.be** (haut de page, section événements, bannière calendrier,
section entreprises + le hero mobile), **circuit-dijon-prenois.com** (hero, grille de tuiles, carrousel
d'événements, bascule de section, mobile), **darrenheath.com** (hero). Le code n'a été lu qu'ensuite,
pour comprendre le mécanisme de ce qui avait été vu.

Retenues :
- [x] **Plein ou contour se règle sur le FOND, pas sur le goût.** VU chez Spa : le même slogan est en
      contour blanc sur la vidéo nocturne du desktop et en plein blanc sur la photo diurne du mobile.
      VU en négatif chez Darren Heath : sa ligne de titre en graisse fine disparaît là où la photo
      s'éclaircit. Pourquoi c'est TPRacing : le site pose déjà « plein contre contour » comme principe
      de charte, il lui manquait le réglage. FAIT le 19/08 (voir Journal et DA).
- [x] **L'accent est réservé au plus PETIT élément.** VU chez Spa : le surtitre « À LA UNE » est
      minuscule et ROUGE, le titre au-dessus est géant et BLANC. L'accent ne devient jamais une surface,
      il reste un mot de 10 px. Pourquoi c'est TPRacing : c'est la formulation positive de la règle
      « l'or est un trait, jamais un aplat » posée le 18/08. Sert de garde-fou, rien à implémenter.
- [x] **La coupe diagonale peut PORTER un signe au lieu d'être une pente nue.** FAIT le 06/09 (chantier
      ouvert le 01/09 et resté non commité, repris, vérifié au pixel sur 7 largeurs, en ligne, voir Journal) :
      `.diag-haut::before`, damier or sur transparent de 10 px tourné sur la pente, sur les 3 bascules
      diagonales du site (accueil trajectoire et galerie, pilote appel final). VU chez Spa, bannière
      « TÉLÉCHARGER LE CALENDRIER » : la photo est séparée du texte par une diagonale, et cette
      diagonale est faite de **trois filets inclinés aux couleurs du drapeau belge**, pas d'un bord net.
      Mécanisme : un dégradé linéaire à bandes dures posé sur l'arête du masque. Pourquoi c'est
      TPRacing : la coupe diagonale (2.3vw) et le damier sont déjà deux mots du vocabulaire maison ;
      les marier met de la MATIÈRE sur une arête qui est aujourd'hui muette. À maquetter hors ligne
      avant de proposer, la bascule de section touche les 5 pages.
- [ ] **Écrire sur une photo, c'est l'assombrir — mais localement vaut mieux que globalement.**
      VU à Dijon : les tuiles de navigation sont des photos **entièrement teintées en marine** avec le
      titre posé dessus, alors que les cartes d'événements, dont le titre est SOUS l'image, gardent
      leurs couleurs pleines. VU chez Spa : même besoin, réponse plus fine, un **dégradé sombre au seul
      pied de l'image**, qui laisse intacts les 70 % du haut. Ce que ça corrige dans notre DA :
      la règle du 10/08 opposait « montage de marque » et « reportage » ; la vraie ligne de partage
      est mécanique, **on teinte quand on écrit dessus**. À reprendre le jour où une image du site
      devra porter du texte.

Écartées, avec le motif :
- Le **badge de catégorie jaune citron** de Spa (« RACE » sur chaque carte) : lisible et utile, mais il
  introduit une SECONDE couleur d'accent à côté du rouge de leur marque. Transposé chez nous, ce serait
  un deuxième or : la charte n'a qu'un accent, l'idée tombe au test n°3.
- Le **titre en italique penché** de Spa et de Dijon : c'est leur manière de dire la vitesse. Korataki
  n'a pas d'italique dessinée et un faux penchage abîmerait la lettre. Langage étranger, test n°2.
- Le **chiffre d'anniversaire en tête** (« 50 ANS » à Dijon) : TPRacing a 2021 comme date de naissance,
  un « 5 ANS » ne dit rien. La bande de chiffres joue déjà ce rôle avec des faits.

Défauts observés chez eux, qui valent avertissement pour nous :
- Dijon écrit « DISPONIBILITÉS DU KARTING » dans une tuile où le titre **touche les deux bords**, sans
  marge, et c'est pire sur mobile. Confirmation extérieure de la règle du 12/08 : une taille de texte se
  règle sur sa case, pas sur la fenêtre.
- Dijon aligne mal ses cartes d'événements : un titre sur deux lignes pousse son lien 24 px plus bas que
  les autres. Une grille de cartes s'égalise sur la ligne de base des liens, pas sur le haut des photos.
- Le widget flottant « Réserver une table » de Dijon **recouvre le texte** sur mobile.

Sites écartés du panel, à ne pas retenter à l'aveugle : **bellracing.com** répond 403 aux robots,
**sparco.it** ne répond pas (délai dépassé), **stilo.it** et **paulsmith.com** posent une modale de
consentement plein écran qui rend la capture inexploitable (Paul Smith **floute** en plus toute la page
derrière la modale). Note d'outillage majeure du jour : le pane d'aperçu reste `visibilityState:hidden`,
donc les reveals au scroll n'y partent jamais et la page ressort BLANCHE ; et l'astuce de la fenêtre très
haute (`--window-size=1280,2800`) ne sert à rien sur un hero en `100vh`, qui s'étire simplement sur toute
la hauteur. La voie fiable, quand l'extension Chrome n'est pas connectée, est de piloter Chrome headless
par le **protocole DevTools** (navigation, retrait des bandeaux, scroll réel, capture, et
`Network.setCacheDisabled` sans quoi on mesure l'ancienne feuille de style).

### Idées de la veille 04/09 (angle neuf : la CLÔTURE, comment un site termine sa page et signe sa dernière image)

Sites REGARDÉS (Chrome headless piloté au protocole DevTools, haut de page + section de contenu + bas de
page, desktop 1280 ET mobile 390, chaque capture relue avant d'écrire ; le code n'a été lu qu'ensuite) :
**prodrive.com**, **tonykart.com**, **kartrepublic.com**, **ming.watch**, **wrc.com**, plus la liste
Awwwards « Sites of the Day » pour voir ce qui se prime en ce moment. Angle choisi parce que le bas de
page n'avait jamais été benchmarké : les six audits précédents avaient regardé les heros, les cartes,
les photos et les liens, jamais la dernière chose qu'un visiteur voit.

Retenues :
- [x] **Deux blocs de nature différente ne se touchent pas, y compris dans le pied de page.** VU chez
      Prodrive : la page ne finit pas sur la grille de liens, elle finit sur une **bande de signature**
      (« PERFORMANCE UNLIMITED. » en capitales + un tracé technique géant en contour qui déborde par la
      gauche), et cette bande est séparée de la grille par un **changement de fond** (blanc → presque
      noir), pas par une marge : elles ne PEUVENT pas se toucher. Vérifié aussi en mobile, où la bande
      survit entière. En revenant sur TPRacing : notre `.signature-charte` (filet + emblème or) et la
      rangée logo / réseaux / liens du pied étaient collées à **0 px d'encre**, sur les 5 pages et sur
      toutes les largeurs. FAIT le 04/09 : intervalle porté au pas vertical du pied (voir Journal).
- [x] **Un monogramme n'est une signature que s'il est seul dans son écran.** VU en négatif sur notre
      propre pied en mobile 390 : le TP or de la signature tombait juste au-dessus du logo TP RACING
      blanc, soit le même monogramme deux fois dans 80 px. Mesure faite avant de conclure : l'écart
      relatif entre les deux marques est constant (0,77 à 0,83 fois la largeur de l'écran de 390 à
      900 px), donc **il n'existe pas de largeur seuil** à partir de laquelle le problème apparaît :
      c'était bien le contact à 0 px qui les faisait lire comme une paire, pas la largeur. Écarter par
      conséquent l'idée de masquer l'emblème sous un point de rupture : ce serait une valeur inventée.
- [ ] **Le chiffre géant en filigrane DERRIÈRE le nom de l'événement.** VU chez WRC, bandeau calendrier :
      chaque manche porte son quantième (« 22 », « 15 ») en très grand, en gris fantôme, derrière le nom
      du rallye, la date et le drapeau. Mécanisme : un simple élément de fond en position absolue, pas
      un pseudo-élément décoratif, le chiffre est du texte, il reste sélectionnable. Pourquoi c'est
      TPRacing : « chiffres outline » et « mots géants derrière la section » sont déjà deux mots du
      vocabulaire maison, et c'est la seule idée vue aujourd'hui qui saurait dater un bloc sans compteur
      vide. ⏳ Bloquée : demande un calendrier réel, à voir avec Thomas.
- [ ] **La prochaine échéance s'écrit en PHRASE, pas en compteur.** VU chez WRC en mobile 390, juste
      sous le hero : « 5 days until the next event » en gros, et dessous, en plus petit et en gris,
      « Round 12 of the 2026 FIA World Rally Championship Season ». Aucun chiffrier heures / minutes /
      secondes, aucune case vide : une phrase qui se lit, et le contexte de la manche en dessous.
      Pourquoi c'est TPRacing : la « bande prochaine échéance sous la nav » est au backlog depuis le
      16/08 et bute sur le risque du compteur creux (contre-exemple hrtdriver.com du 03/08) ; cette
      forme-là le désamorce, puisqu'une phrase sans date à annoncer ne s'affiche simplement pas.
      ⏳ Bloquée : demande une date de course réelle de Thomas.
- [ ] **La ligne de marque comme dernier mot de la page.** VU chez Prodrive (« PERFORMANCE UNLIMITED. »
      posé APRÈS la grille de liens, sur son propre fond). Chez nous la dernière chose lue est la ligne
      de copyright. L'accroche « Le volant se transmet » existe déjà, elle n'est que sur le hero de
      l'accueil. ⏳ Non implémenté sciemment : réemployer une accroche éditoriale au pied des 5 pages
      est une décision de marque, pas un réglage, à valider par Thomas avant de la poser.
- [ ] **La signature manuscrite du fondateur comme ligne de marque.** VU chez Kart Republic : leur seule
      accroche est « we are republic, we are one. » écrite À LA MAIN et signée « Dino Chiesa », posée nue
      sur un bandeau clair, sans cadre ni carte. Confirme l'item « scan de la signature à vectoriser »
      déjà au backlog depuis le 18/07. ⏳ Bloquée : demande un scan de Thomas (ou de Patrice).

Écartées, avec le motif (pour ne pas les re-proposer) :
- **Le bloc « In The Press » en logos nus** (VU chez MING : cinq logos de publications en gris uniforme,
  posés sans carte ni cadre sur un aplat pâle). Séduisant, mais notre section « Ils parlent de nous »
  cite deux articles et deux reels, pas des rédactions-partenaires : des logos de presse nus ici
  laisseraient croire à une revue de presse fournie. Et les 3 cartes ont déjà reçu leur liseré damier
  le 18/08. Rien à changer.
- **Les icônes de réseaux en couleurs de plateforme** (VU chez Kart Republic : Facebook bleu, Instagram
  dégradé, YouTube rouge, en ronds alignés au centre d'un fond noir, plus un crédit d'agence en pied).
  Contre-exemple utile : c'est exactement l'interdit « rangée d'icônes rondes bien alignées » de la DA,
  et ça fait entrer cinq palettes étrangères dans un écran. Nos six carrés biseautés monochromes sont
  la bonne réponse, l'entrée de DA est confirmée telle quelle.
- **Le hero qui est la dernière actualité** (VU chez Tony Kart : le haut de page est le titre du dernier
  communiqué de course, pas une accroche de marque). Écarté : ça suppose un flux d'actualités nourri,
  et TPRacing a fait le choix inverse d'une accroche identitaire (« Le volant se transmet ») validée
  le 09/07. À reverser plutôt à la question de la fraîcheur, si Thomas ouvre un jour une rubrique actus.
- **Le glyphe de lien tiré du logo** (VU chez Tony Kart : le « // » de leur logo devient le chevron
  « » » de tous leurs liens « lire la suite »). Le mécanisme est juste, mais TPRacing l'applique DÉJÀ
  avec le slash de ponctuation graphique : rien à importer, la case est cochée depuis l'origine.

Sites à connaître pour les prochaines veilles : **wrc.com** garde son bandeau de consentement même après
neutralisation (sélecteurs OneTrust non standard, les captures sont voilées d'un panneau blanc central) ;
**kartrepublic.com** rend son hero en vidéo, qui ressort en aplat noir dans une capture headless ;
**tonykart.com** superpose sa barre verte de marque AU TRAVERS du titre en mobile (le titre devient
illisible sur trois mots), contre-exemple de mobile non soigné, à citer.

### Idées de la veille 08/09 (angle neuf : L'EN-TÊTE, le seul bloc que le visiteur revoit sur les 5 pages)

Sites REGARDÉS (Chrome headless piloté au protocole DevTools, haut de page + section de contenu +
descente profonde, desktop 1280 ET mobile 390, menu mobile ouvert par script quand il existe ; chaque
capture relue avant d'écrire une ligne, le code n'a été lu qu'ensuite) : **caterhamcars.com**,
**kartcrg.com**, **birelart.com**, **oscarpiastri.com**, **sauber-group.com** (site Audi Revolut F1),
**studiofreight.com**, plus la liste Awwwards « Sites of the Day » du jour. Angle choisi parce que les
veilles précédentes ont regardé les heros et les cartes (16/08), la matière photographique (19/08) et
la clôture de page (04/09) : jamais la barre du haut, alors que c'est le seul bloc que le visiteur
revoit sur les cinq pages.

Ce qui a été VU, avant toute lecture de code :
- **Caterham** (la marque même que vise TPRacing) : barre noire pleine dès le pixel 0, jamais
  transparente sur le hero, jamais modifiée au scroll, la même à 2 814 px de descente qu'en haut.
  Huit liens en bas-de-casse, plus UN seul élément à droite, le sélecteur de pays « France ». Et,
  mesuré : sous 1 200 px les huit liens disparaissent d'un coup au profit d'un burger, qui ouvre un
  panneau noir plein écran où les liens sont posés en colonne EN BAS du panneau, le haut restant vide.
- **CRG** : en-tête à deux étages (rangée logo, puis rangée de liens). L'onglet actif n'est pas
  souligné, il est un BLOC ROUGE PLEIN derrière le mot, de la hauteur entière de la rangée. Et ce même
  bloc rouge sert d'étiquette de section dans le contenu (« RACING LINE », « RACING TEAM ») : le
  marqueur de nav et le label de rubrique sont le MÊME objet. En mobile, le burger passe à GAUCHE et
  le logo au centre.
- **Birel ART** : nav catalogue complète (huit liens + trouver un revendeur + recherche + langue +
  bouton e-commerce). En mobile, tout s'efface derrière un burger qui est un CARRÉ ROUGE PLEIN, la
  couleur de marque servant de sol au bouton.
- **Oscar Piastri** (pilote pro) : la barre porte TROIS choses. Le logo, un seul menu déroulant
  « Latest news », un bouton blanc « Official store ». Rien d'autre, ni en desktop ni en mobile.
- **Audi Revolut F1** : logo à gauche, deux glyphes à droite (compte, burger) et RIEN d'autre à
  1 280 px : toute la navigation est derrière le burger même en desktop. Et la barre DISPARAÎT
  complètement dès qu'on descend.

Retenues :
- [x] **Ce qu'une barre ne peut pas tenir doit exister ailleurs dans la page.** C'est la leçon commune
      aux six sites : tous cachent des liens, aucun ne les supprime : Caterham, Birel ART et CRG les
      versent dans un panneau, Piastri n'en a que deux à porter. Chez TPRacing, qui n'a pas de panneau,
      les deux ancres d'accueil étaient purement retirées sous 820 px et « La trajectoire » n'était plus
      liée NULLE PART. Corrigé le jour même, voir le Journal du 08/09.
- [ ] **Le marqueur d'onglet actif et l'étiquette de rubrique sont le même objet** (VU chez CRG, bloc
      rouge plein). Pourquoi c'est TPRacing : notre filet or qui glisse sous le lien actif ne se
      retrouve nulle part ailleurs dans le site, alors que la pastille damier des kickers, elle, est
      déjà notre étiquette de rubrique. Piste : que l'état actif de la nav porte la pastille damier
      plutôt qu'un filet neutre. ⏳ Non implémenté aujourd'hui : c'est une modification du seul
      micro-geste validé de la nav (soulignement or, backlog du 10/07), à regarder à froid un jour de
      design, avec un avant/après.
- [x] (27/11 : caduc, le flou de la nav a disparu avec la refonte v3 du 23/09) **La barre qui ne change jamais d'état** (VU chez Caterham : même fond noir plein en haut de page
      et à 2 814 px). Chez nous la nav est transparente sur le hero puis devient un plateau blanc cassé
      à 95 % avec `backdrop-filter: blur(9px)`. À 95 % d'opacité le flou n'a presque rien à flouter :
      c'est un effet qui coûte une couche de composition et ne se voit pas, donc « un effet, pas de la
      matière » au sens du test des 4 questions. ⏳ À trancher par une mesure au pixel (comparer la
      barre avec et sans le flou sur une photo contrastée) avant de toucher à quoi que ce soit.

Écartées, avec le motif :
- **Toute la navigation derrière un burger en DESKTOP** (VU chez Audi Revolut F1). Pour une écurie de F1
  dont tout le monde connaît déjà le nom, cacher le menu est un luxe. TPRacing cherche des partenaires :
  « Devenir partenaire » doit rester lisible en permanence, et c'est déjà notre seul bouton plein.
- **La barre qui disparaît au scroll** (même site). Notre nav sert aussi de repère de marque sur des
  pages longues, et le logo qui bascule blanc→couleur au scroll est un geste maison validé le 09/07.
- **Le burger à gauche et le logo centré en mobile** (VU chez CRG). C'est un déplacement du logo, donc
  de la marque, pour un gain nul chez nous : notre barre mobile n'a pas de burger à loger.
- **La couleur de marque en aplat plein sur le bouton de menu** (VU chez Birel ART, carré rouge plein).
  Interdit maison du 18/08 : chez nous l'or est un trait, un contour, un texte ou un damier, jamais une
  surface, sauf le seul bouton d'action, « Devenir partenaire ».

Sites à connaître pour les prochaines veilles : **jota.gp N'EXISTE PAS** (DNS mort, le bon domaine est
jota.sport, qui ne répond pas non plus depuis ce poste) ; **aesop.com/fr** sert un interstitiel plein
écran au lieu de sa page en headless ; **studiofreight.com** et **jota.sport** ignorent `window.scrollTo`
(défilement piloté en JS, `scrollY` reste à 0 et les trois captures sortent identiques) ; **sauber-group.com**
garde son panneau Usercentrics malgré la neutralisation et assombrit toute la page.

### Chantier du 22/09 bis (hors routine, demande de Thomas) : la matière photographique

- [x] **Étalonnage maison des dix photos de reportage** (galerie, cartes disciplines, bande
      partenaires) depuis les originaux pleine résolution retrouvés sur le T7. Recette complète
      au journal de DA du 22/09. Le site en ressort 30 Ko plus léger.
- [x] **QUESTION THOMAS : trois photos n'ont pas d'original retrouvé sur le T7**
      (`galerie-leader` « en tête de peloton, Lyon 2020 », `karting-pluie` de la carte Karting,
      `pilote-simu` de la carte Simracing). Elles ont été étalonnées depuis le fichier publié,
      donc avec une génération de compression de plus que les sept autres. Si les originaux
      existent quelque part (iCloud, disque, téléphone), les remettre sur le T7 et je les
      reprends proprement.
      Refermée sans Thomas le 03/11 : l'original de `pilote-simu` est sur le T7 (Photos Simulateur/
      GPI Photo/IMG_1189.JPG, retrouvé par appariement SIFT), `galerie-leader` et `karting-pluie` ne
      sont plus publiées depuis la v3.
- [ ] Écarté avec motif : pousser l'étalonnage plus loin (force 1,0 et au-delà). Testé et
      regardé en planche : au-delà de 0,8 la photo de pluie perd son gris de pluie, et le
      rendu commence à se voir. Une photo de reportage reste une photo de reportage.
- [ ] Non traité, hors périmètre de ce chantier : les trois photos d'héritage (publiées brutes
      par décision du 10/08), le teaser pilote et le collage des origines (montages de marque
      déjà duotonés), les logos partenaires.

### Chantier du 22/09 (axe A) : la famille des cartes claires

- [x] **contact.html portait encore la barre or pleine en tête de ses 3 cartes**, l'interdit du
      18/08, parce que le chantier de ce jour-là n'avait repassé que les 6 cartes de l'accueil.
      Liseré damier marine + or posé, et la recette déplacée dans `assets/styles.css` pour les
      trois familles de cartes (une signature partagée ne vit pas dans le `<style>` d'une page).
- [x] **La ligne d'action des 3 cartes de contact ne s'alignait pas** (34 px d'écart à 1280 px,
      variable selon la largeur) : rangées partagées en `subgrid` au-dessus de 901 px, sous
      `@supports`. Applique la règle du 19/08 tirée de circuit-dijon-prenois.com.
- [x] **Les libellés techniques des boutons de contact étaient TRONQUÉS de 901 à ~1210 px**
      (jusqu'à 46 px perdus sur l'adresse email, 25 px sur le pseudo) : le bouton rogne pour son
      biseau et une chaîne sans espace ne se coupe pas. `<wbr>` aux points de coupure sensés plus
      `overflow-wrap: anywhere`. Défaut préexistant, invisible à tous les audits précédents.
- [ ] Écarté avec motif : donner aux cartes de contact le balayage or au survol des cartes de
      l'accueil. C'est un effet, pas de la matière, et la sobriété de contact.html est assumée
      depuis le 11/08. Ne pas re-proposer.
- [ ] Mesuré et laissé : padding de carte 30/26 sur contact contre 26/24 sur l'accueil. 4 px,
      et les deux familles ne se voient jamais dans le même écran.

### Constats de l'audit RENDU À TOUTES LES LARGEURS n°3 du 02/12 (5 pages x 41 largeurs, 320 à 1680 tous les 40 px)

- [x] **contact.html, titre hors de sa colonne de 901 à 1320 px**, T de « projet » sur le liseré or vers 1000 px.
      Corrigé le 02/12 (commit 0c92460) : `max-width` et corps du h1 calculés sur la même largeur (voir Journal).
- [x] **20 espaces sécables avant « : ? ! » sur les 5 pages** (lignes commençant par « : » à 1000 px sur
      contact.html). Corrigé le 02/12 : `&nbsp;`. À tenir pour tout texte ajouté (la routine feed Insta comprise).
- [ ] **pilote.html « Les derniers posts » (SECTION INTERDITE à cette routine, pour `maj-feed-insta-site` ou Thomas)** :
      sous 721 px la grille passe à 2 colonnes, les 3 posts font 2 + 1 et le 3e reste seul avec une case vide à sa
      droite, puis « Tout voir » s'étire en bandeau (règle `max-width: 720px` qui donne `grid-column: 1 / -1` à la
      tuile quelle que soit sa place). Touche tous les téléphones. Correctif prêt, non appliqué : dans ce media query,
      remplacer la règle de `.insta-plus` par `.insta-grid .insta-plus:nth-child(2n) { grid-column: auto;
      aspect-ratio: 4 / 5; padding: 26px; }` et `.insta-grid .insta-plus:nth-child(2n + 1) { grid-column: 1 / -1;
      aspect-ratio: auto; }` : avec 3 posts, la tuile devient la 4e case d'un carré 2 x 2 (même logique que la règle
      `3n + 1` du desktop) ; vérifier que « @thomaspaponeracing » (`nowrap`) tient dans 131 px à 320.
- Laissés : décors géants rognés (404, mentions, bandeaux de fin), liens dans le texte de 19-20 px de haut
  (exception « en ligne » de 2.5.8). 0 erreur console, 0 débordement de page sur les 205 mesures.

### Constats de l'audit QUALITÉ VISUELLE n°4 du 28/11 (5 pages x 1280 et 390 en DPR 2, 75 vues, 22 fichiers image neufs depuis le 03/11)

- [x] **Pied sur téléphone : un lien orphelin, différent selon la page** (« Contact » seul sur l'accueil, « Partenaires » seul
  sur contact.html, « Contact » seul entre 481 et 580 px sur mentions et 404). Sous 600 px, grille de 2 colonnes alignées,
  `padding-block: 3px` (cible 35 px de haut). Commit 7c04fb7.
- [x] **Ligne de fidélité des partenaires coupée « présentes à / chaque saison »** en 390 : deux moitiés insécables, la
  coupure tombe au slash (320 à 430 : 2 lignes nettes ; dès 480 : 1 ligne). « Lapeyrouse, France » insécable au pied des 5
  pages. Commit 7c04fb7.
- [x] Contrôlé propre : les 22 fichiers ajoutés depuis le 03/11 (tailles -xl, -l, -pl, -ml, frise 600w) n'ont aucune bande
  incrustée (seuls le fond low-key de `pilote-simu` et la marge transparente du détourage `hero-car47-ml` sortent au scan,
  voulus) ; leurs 13 paires AVIF/WebP ont mêmes dimensions et écart moyen 1 à 5/255 ; toutes les images affichées ont une
  résolution effective ≥ 2,3 à DPR 2 une fois chargées (les 4 alertes à 1,2-1,45 étaient l'attribut `src` de repli lu avant
  le chargement paresseux du `<picture>` : artefact de mesure, à filtrer la prochaine fois) ; 0 erreur console sur les 10 cas.
- [x] Réfuté : « débordement » de `.kart.k20` (scène « Le volant se transmet ») à toutes les largeurs, rogné par son parent,
  déjà classé faux positif le 21/11.

### Constats de l'audit QUALITÉ VISUELLE n°3 du 03/11 (5 pages x 1280 et 390 en DPR 2, 88 fichiers image scannés)

- [x] **Tracés Academy ouverts rangée centrée** (accueil) : `animation-range: entry 20% cover 55%` → `entry 10% cover 35%`.
  Avant : dashoffset 0,05 à 0,10 rangée au centre de l'écran en 1280, 0,07 à 0,10 pour la 2e rangée en 390. Après : 0
  dès 60 % de la hauteur. Commit 8b2511e.
- [x] Contrôle neuf : **chaque AVIF comparé à son repli WebP** (40 paires) : mêmes dimensions, décalage moyen < 1/255,
  écart absolu moyen 1 à 5/255, détail fin équivalent. Un navigateur sans AVIF voit la même image.
- [x] Réfuté : **bande sombre de 7 px au bord gauche de `contact-tete`** (desktop seulement, les `-m`/`-ml` n'en ont pas).
  Invisible : le panneau est plus haut que le ratio du fichier, `object-fit: cover` à 38 % rogne ~80 px à gauche, et le
  `clip-path` en biais masque de toute façon les 3 premiers pixels. Ne pas recompresser pour ça.
- [x] Réfutés (déjà vus le 30/09 ou attendus) : alpha résiduel 1 à 34 sur le cadre des détourages hero (invisible) ;
  bande basse de `pilote-regard-pl` (17 px, la même que le `-p`, sous la bande cinéma) ; haut uni de `pilote-simu-p`
  (fond low-key) ; marges blanches des logos partenaires (cellules blanches) ; titre « Le volant se transmet » pâle sur
  une vue = scène épinglée en cours d'animation, voulu.
- [x] Non audité exprès : les assets de l'intro aux 5 feux (montrés 1 s, filés, AIMÉS par Thomas) et les posts Instagram
  (routine maj-feed-insta-site).

### Constats de l'audit de COHÉRENCE DE LA DA du 11/08 (5 pages regardées, desktop 1280 + mobile 390)

Corrigés le jour même :
- [x] La seule liste de contenu du site (mentions légales, 3 lignes) sortait en **puce ronde du
      navigateur**, seul élément graphique hors charte encore visible. Remplacée par le carré
      biseauté or, en règle globale `main ul` pour que la puce du user-agent ne puisse pas revenir
      par une page future, avec `role="list"` (le `list-style: none` fait perdre le rôle liste sous
      Safari/VoiceOver).
- [x] Légende de la 3e photo d'héritage : « Formule Ford 1988 / **la piste en héritage** » répétait
      mot pour mot le h2 de sa propre section, à moins d'un écran de distance, alors que les dix
      autres légendes du site suivent « sujet / lieu année ». Passée à « le passage en voiture »,
      information réelle déjà portée par le paragraphe voisin.

Réfutés, à ne pas « corriger » un autre jour (motifs) :
- La bande claire en bas du teaser pilote n'est PAS un artefact d'étalonnage : c'est un marquage
  au sol peint, vérifié par zoom sur le fichier source. Même piège que la photo `feed-racing` du 10/08.
- Bascule marine → clair en bord DROIT sur contact.html et mentions-legales.html : cohérent.
  `diag-haut` marque l'ENTRÉE dans une section marine ; ces deux pages ouvrent sur leur en-tête,
  sans section précédente à couper.
- Badges numérotés or pleins sur l'accueil contre marine sur pilote.html : deux objets différents.
  Les trois disciplines sont égales et n'ont aucune hiérarchie à marquer ; les quatre étapes du
  parcours en ont une, et l'or y désigne l'objectif Caterham.
- « la suite s'écrit » présent dans l'étape 03 et dans le titre du CTA final de pilote.html :
  écho de marque volontaire, séparé par une section entière, contrairement à la légende ci-dessus.
- contact.html est la page la plus pauvre en vocabulaire (aucun mot géant, aucune photo, aucun
  damier) : c'est de la sobriété assumée. Y ajouter du décor irait contre le « ça en fait trop »
  du 25/07, et la leçon du 09/08 dit qu'un ornement posé partout redevient un gabarit.
- Classes mortes `h2-part` et `txt` dans index.html (héritées de jeu.html) : laissées. Elles ne
  produisent rien et ne gênent rien ; les retirer risquerait un sélecteur d'enfant pour un gain nul.

Observations sans correction, à instruire un jour avec Thomas :
- [ ] La case la plus grande de la galerie marine est le POSTER de la vidéo, soit un aplat blanc
      au logo couleur (frame finale du sting). La règle charte est respectée (logo couleur sur fond
      clair) et le poster est transitoire, mais c'est le plus grand élément d'une section de photos
      de course. À trancher avec Thomas plutôt que d'imposer un choix.
- [ ] Légende « Trois de front / corps à corps » : seule légende de galerie sans lieu ni année,
      et ses deux membres se redisent. On ne connaît pas le lieu de la photo, donc rien inventé.

### Constats reportés de l'audit SEO du 06/08 (à traiter un jour de dimension adaptée)

Perf (pour le prochain jour d'audit performance) : TOUS TRAITÉS LE 08/08, voir le Journal.
- [x] Vidéo de la galerie : 8,47 Mo en 1600x900 à 3,7 Mbit/s, sans variante allégée. Le chargement est déjà
      différé depuis le 27/07, mais le poids reste énorme dès qu'un visiteur mobile la déclenche : ré-encoder
      une version 1000 px pour les petits écrans (source `<video>` avec media) ou baisser le débit.
      FAIT 08/08, et le vrai défaut était plus grave : le fichier était encodé en **H.264 High 4:4:4
      Predictive** (`avc1.F40028`), un profil hors du socle web, sans décodeur matériel. Passé en 4:2:0 High
      1280x720 (3,90 Mo) + source 854x480 pour les téléphones (1,49 Mo).
- [x] Les 4 logos de marque sont restés en PNG (97 Ko au total) alors que tout le reste du site est en AVIF/WebP.
      TRAITÉ AUTREMENT le 08/08 : le vrai gain n'était pas le format mais le CALIBRE (ils étaient servis 4,8×
      trop grands). Redimensionnés, ils passent de 68,5 à 36,4 Ko sur les 5 pages, sans toucher au markup de la
      nav (ni au morph View Transition, ni au nom accessible). Le PNG est conservé : `logo-couleur-degrade.png`
      sert de `logo` au JSON-LD, et un `<picture>` dans la nav aurait fragilisé le swap clair/sombre.
- [x] Attribut `sizes` deux fois trop grand sur les deux photos d'héritage : le navigateur télécharge la grande
      variante pour un affichage moitié moins large. FAIT 08/08 (mesuré : 249 px affichés contre 500 déclarés).
- [x] Logos partenaires servis environ deux fois trop grands (autour de 280 Ko pour une bande décorative).
      FAIT 08/08 : 249,3 -> 103,4 Ko (-59 %), chacun ramené au DPR2 exact de sa tuile.
- [x] `@font-face` Korataki 400 déclaré mais jamais utilisé (35 Ko de police morte dans le dépôt ; jamais
      téléchargée par le navigateur, donc coût nul à l'affichage, mais autant nettoyer). FAIT 08/08.
- [x] Fond décoratif `collage-origines.webp` (127 Ko) chargé dans la première salve de l'accueil.
      TRAITÉ AUTREMENT le 08/08 : à 2400 px il n'était PAS surdimensionné (c'est le DPR2 d'une bande pleine
      largeur). Plutôt que d'ajouter un différé JS, ramené à 1800 px / q72 = 74,6 Ko — invisible sous son
      scrim marine de 55 à 62 %, vérifié par comparaison sous voile.

Nouveau constat du 08/08, pour la routine du feed Instagram (section interdite à cette routine) :
- [ ] Les 3 vignettes de posts sont servies en 720 px de large pour un affichage de 146 px sur mobile
      (2,46× le DPR2). Les régénérer autour de 400 px ferait gagner environ 250 Ko sur `pilote.html`.

Pour la routine du feed Instagram (`maj-feed-insta-site`, section « Les derniers posts » interdite à cette routine) :
- [ ] `pilote.html` alt du post du 15/07 : « Monoplace TPRacing en piste, monogramme TP » laisse entendre que
      l'association possède la monoplace. C'est la voiture de l'école, décrite ailleurs sur le site comme
      « Monoplace de l'école FEED Racing France en piste ». À aligner.
- [ ] `pilote.html` alt du post du 13/07 : « dossard 32 » met en avant un numéro qui n'est pas le 47. La règle
      du site est de ne citer aucun autre numéro. À retirer de l'alt.

### Constat de l'audit LIENS n°5 du 07/12

- [x] RÉSOLU le 12/12 (alpes-is.com de nouveau en 200, avec et sans www, titre « ALPES » servi ; panne passagère, lien gardé) : **Alpes Industries Services : site en erreur 500** (« Error establishing a database connection », WordPress,
  constaté le 07/12 en curl et dans le Chrome connecté ; sain le 18/11). Lien de la tuile gardé tant que la panne
  peut être passagère. À relire aux prochains runs : si le site est toujours en erreur au 14/12, poser la question à
  Thomas (tuile sans lien comme GPI, ou nouvelle adresse du partenaire), rien retiré sans lui.

### Constats de l'audit LIENS du 24/08 (49 URL externes, 68 liens internes, 203 refs d'assets)

- [x] **La tuile SMD pointait vers le site du partenaire voisin.** Corrigé le 24/08 : `hexagonemotors.fr`
  remplacé par `servicematerieldistribution.com` sur les 2 occurrences de la bande (lot visible et copie
  de boucle). Preuves : hexagonemotors.fr est un concessionnaire auto qui ne mentionne SMD nulle part,
  le registre donne SARL SERVICE MATERIEL DISTRIBUTION, SIREN 498 226 968, 965 route du Pont 69330 Jons,
  NAF 3312Z, et le logo de leur site est identique au fichier `smd.webp` de la bande. Leur site date de
  février 2025, soit APRÈS la construction de la bande, ce qui explique le lien de dépannage d'origine.
  Canonique = domaine nu sans www.
- [x] **QUESTION THOMAS, lien Facebook en cul-de-sac pour tous les visiteurs.** RÉGLÉ le 30/09 (voir Journal).
  `facebook.com/thomas.pne.9` renvoie « Ce contenu n'est pas disponible pour le moment » à toute personne
  non connectée. Ce n'est pas un blocage anti-robot : un profil public témoin s'affiche complètement dans
  la même session de capture, et la version mbasic renvoie une erreur elle aussi. Le lien vit à 7 endroits :
  le pied des 5 pages, la puce réseaux du hero de pilote.html, et le `sameAs` du JSON-LD de pilote.html.
  Deux issues possibles, aucune n'est prise sans toi. (a) Rendre le profil visible publiquement côté
  Facebook, rien ne change sur le site. (b) Retirer Facebook des réseaux affichés, ce qui touche ta règle
  des 6 icônes au pied de toutes les pages. Rien n'a été modifié en attendant.
- [ ] Partenaires sans lien, réexaminés et confirmés sans site : GPI Grayel Protection Incendie (le domaine
  `gpi-incendie.fr` existe mais ne sert qu'un gabarit Webador non publié), AMS Rénov Bâtiment, Les Frang'Ain,
  DMPI, Midas Lyon Tête d'Or. Les 5 tuiles restent des blocs sans lien, ce qui est le motif déjà en place.
  À reprendre au prochain audit de liens, un site peut ouvrir comme celui de SMD l'a fait.
  **Repris le 29/09** : Midas Lyon Tête d'Or AVAIT une page officielle, ratée le 24/08 parce que midas.fr
  renvoie 403 à curl (`midas.fr/centres-auto-midas/.../lyon-tete-dor_1614`, 115-117 rue Sully 69006, ouverte
  dans le navigateur) : tuile liée. Les 4 autres restent sans lien (reconfirmé le 27/10) : GPI toujours « Site non publié » Webador,
  Les Frang'Ain n'a que Facebook et Instagram (96 rue Pierre Poivre, Villars-les-Dombes), `amsrenova.com` est
  un HOMONYME d'Île-de-France (AMS Rénov Bâtiment est à Parcieux 01600, aucun site), DMPI a des homonymes
  (Montélimar, Chalamont) et rien ne permet de trancher sans Thomas.
  **Reconfirmé le 18/11** : GPI toujours « Site non publié » Webador (403) ; `dmpi.fr` = DMPI de Montélimar (Drôme,
  fournitures industrie, TP et agriculture, créée en 2008), homonyme probable, non lié sans l'accord de Thomas.
- [x] (ÉCARTÉ avec motif le 07/10, voir Journal) Report SEO, pas traité ce jour : sur pilote.html, contact.html et mentions-legales.html, le JSON-LD
  référence `.../#site` alors que ce nœud n'est défini que sur l'accueil. C'est une pratique courante et
  tolérée, mais un nœud WebSite répété sur chaque page serait plus robuste. À trancher un jour de
  dimension SEO.

### Constats de l'audit ACCESSIBILITÉ du 06/09 (5 pages x 2 largeurs, plus mesures au pixel)

- [x] **La bande partenaires n'avait aucune commande d'arrêt sur écran tactile.** Ses deux seules
  pauses étaient `:hover` et `:focus-within`, or un téléphone rapporte `pointer: coarse` et
  `hover: none` (mesuré dans un Chrome émulé en tactile) : la première règle ne peut jamais
  s'appliquer, et la seconde suppose de poser le focus sur une tuile, c'est-à-dire d'ouvrir le site
  du partenaire. Vitesse mesurée : 71,2 px/s en 390 et 131,6 px/s en 1280, pour des liens de 150 px
  de large. WCAG 2.2.2 niveau A. Corrigé le 06/09 par un bouton de défilement biseauté sous la
  bande, plus un mur statique en `html:not(.js)` pour qu'il n'y ait jamais de mouvement sans
  commande.
- [ ] **`target="_blank"` sans indication dans le nom accessible, sur 60 liens des 5 pages** (les 6
  icônes de réseaux au pied de chaque page, les 13 tuiles partenaires, les liens de presse, les
  boutons de contact, les liens externes des mentions légales). Tous portent déjà `rel="noopener"`
  et un nom accessible explicite, et l'ouverture dans un nouvel onglet est un choix assumé pour ne
  pas perdre le visiteur. Le point est advisory (technique G201), pas un échec AA : un lecteur
  d'écran n'annonce pas le changement de fenêtre de façon fiable. Deux façons de le traiter le jour
  où on le traite : suffixer les `aria-label` (« Instagram, nouvel onglet »), ce qui alourdit 60
  intitulés, ou poser un glyphe maison de lien sortant, qui existe déjà en clair sur la tuile
  « Tout voir @thomaspaponeracing ↗ » de pilote.html. À trancher avec Thomas, rien changé.
- [x] **`src=""` sur l'image de la lightbox : l'accueil téléchargeait sa propre page en double.**
  Trouvé par le harnais de vérification, qui signalait `index.html` comme image cassée sur l'accueil
  à toutes les largeurs. Une source vide n'est pas une source absente : elle se résout sur l'URL du
  document, donc `<img class="lb-img" src="">` déclenchait une vraie requête de `index.html` à chaque
  visite. Corrigé le 06/09 en retirant l'attribut (le script pose la vraie source à l'ouverture) :
  `performance.getEntriesByType('resource')` ne montre plus aucune entrée `index.html`, et la
  lightbox a été rouverte pour contrôle (bonne image, focus sur le bouton Fermer, Échap qui rend le
  focus à la vignette).
- [x] Le bouton de pause de la bande arrive dans l'ordre de tabulation APRÈS les 13 tuiles qu'il
  commande. Sans conséquence aujourd'hui, la bande se figeant déjà au `:focus-within` dès la
  première tuile, mais si le `:focus-within` disparaissait un jour il faudrait remonter le bouton
  avant la bande.
      CADUC 29/11 : bande et bouton de pause retirés par la v3, plus aucun élément animé en boucle à mettre en pause sur l'accueil.

### Constats de l'audit ACCESSIBILITÉ du 15/11 (5 pages x 1280 et 390, axe-core 4.10.2 WCAG 2.2 AA + contraste au pixel + parcours clavier + contraste forcé + mouvement réduit)

- [x] **Étapes inactives du rail de la frise (pilote.html) à 3,4:1** (`.rail a`, 15 px, blanc cassé à 38 % sur le marine
  des chapitres). Passé à 60 % : 6:1 sur #1E2635, 6,5:1 sur #141B28. L'étape active reste blanc plein + trait rouge 34 px.
- [x] **Contraste forcé Windows, jamais audité avant** : les fonds passent aux couleurs système, pas les images. En thème
  sombre le logo couleur de l'en-tête finissait en T marine sur noir ; en thème clair le logo blanc du pied aurait
  disparu sur blanc. `content: url()` sous `(forced-colors: active) and (prefers-color-scheme: …)` : logo blanc sur fond
  sombre, couleur sur fond clair, rendu normal inchangé (vérifié dans les 3 modes, captures). Le reste tient en contraste
  forcé : boutons biseautés lisibles en plaque, titres sur aplat, focus visibles.
- [ ] **L'or sur clair** (« avec nous », 2,37:1 ; « Le volant, lui, se transmet. » de la 404, 2,37:1) : toujours la
  question du 15/07 à Thomas, rien changé.
- Propre : 0 autre violation axe ; les 2 alertes sur « Le volant / se transmet » de l'accueil sont un artefact
  (titre lu avant sa révélation au scroll), mesuré en place au pixel il passe. Parcours Tab : 42/35/24/23/22 arrêts en
  1280 et 40/28/22/21/20 en 390, anneau visible partout, aucun focus couvert ni hors écran, aucune cible < 24 px. 0
  animation en cours sous `prefers-reduced-motion`, 0 erreur console.

### Constats de l'audit ACCESSIBILITÉ du 11/10 (5 pages x 1280 et 390, axe-core 4.10 WCAG 2.2 AA + parcours clavier + espacement de texte 1.4.12)

- [x] **Labels de la frise de pilote.html à 4,2:1** (« Simulateur / chaque semaine », « École Actua ») : le
  marine posé sur l'aplat or était passé à `opacity: .8`. Opacité retirée, 5,96:1. La hiérarchie tient par
  la typo (Bebas capitales contre titre Korataki), pas par l'atténuation.
- [x] **Or foncé de « 18 entreprises / 4 présentes »** (`.fidelite b`) : #9A6A10 faisait 4,41:1, passé à
  #8F661A (4,81:1, la valeur recommandée le 15/07, déjà sur un or foncé, rien d'élargi).
- [x] **Le mot « vert » de la bande origines** : le vert charte fait 4,2:1 sur le blanc cassé à 15 px. Une
  nuance plus sombre de la même teinte (#3A7C68, 4,6:1) pour ce seul mot. Le vert du titre « Se transmet »
  et de la bande reste le vert charte (texte large, 3:1 suffit).
- [x] **Le focus passait SOUS le voile de l'intro** (WCAG 2.4.11) : un Tab dans les 2,5 premières secondes
  posait le focus sur « Aller au contenu » puis le logo, couverts par `#intro` (z-index 999). Remède : toute
  touche pendant l'intro retire le voile d'un coup (pas de fondu, sinon 0,4 s de focus caché encore) et lance
  les reveals. Le visiteur à la souris ne voit aucun changement.
- [x] **1.4.12 à 320 px** (line-height 1.5, letter-spacing .12em, word-spacing .16em) : le bouton « Devenir
  partenaire » sortait de 12 px à droite sur les 5 pages, et « THOMAS » de 13 px sur pilote.html. Le bouton
  passe sur deux lignes au lieu d'être rogné (`white-space: normal` sous 384 px, sans effet en temps normal) ;
  le h1 du pilote passe de 11,4vw à 10,6vw sous 360 px, car à 320 px il débordait DÉJÀ sa colonne de 9 px
  sans aucun réglage (vu par la comparaison de géométrie avec la prod). Garde-fou `overflow-wrap: break-word`
  sur h1-h3. Premier essai écarté : `overflow-wrap: anywhere` sur ce h1 coupait « THOMA / S » à 320 px en
  temps normal.
- [ ] **L'or #D49726 sur fond clair, deux cas qui restent** : « avec nous » du titre « Ils roulent avec nous »
  (2,38:1, il faut 3:1 même en texte large) et « Le volant, lui, se transmet. » de 404.html (15 px, il faut
  4,5:1). C'est la question du 15/07 à Thomas, qui couvre donc aussi les TITRES et pas seulement les petits
  labels. Rien changé.
- Propre : 0 autre violation axe (noms accessibles, alt, landmarks, ordre des titres, `target-size`), 0
  animation en cours sous `prefers-reduced-motion` sur les 5 pages, intro coupée en reduced-motion, anneau de
  focus visible sur chacun des 20 à 42 arrêts de tabulation par page, 0 erreur console. Les arrêts signalés
  « hors écran » au premier passage étaient le défilement doux pas encore fini (revérifié à 1,5 s, captures).
  Faux positif écarté : « 1987 / 2026 / Patrice / Thomas » blanc sur blanc selon la sonde, en réalité sur le
  bandeau vert (pseudo-élément), 4,2:1 en texte large.

### Constats de l'audit CONSOLE ET JS du 12/09 (5 pages, parcours nominal + interactions + sans JS + instrumentation)

Le défaut principal (bandeau qui démarre seul, sans arrêt possible sur écran tactile) a été corrigé le
jour même. Ce qui suit a été trouvé et NON corrigé, faute d'être un défaut actif aujourd'hui.

- [x] (16/11 : caduc, le bloc v3 n'a plus ces déréférencements) **Ordre de fragilité dans le bloc de script d'index.html.** Onze fonctionnalités y vivent dans UN
  seul `<script>` : bandeau, ligne de course, intro, compteurs, parallax, barre de nav, vidéo, emblème
  incliné, commande de la bande partenaires, lightbox. Une exception qui s'échappe de l'une **tue
  silencieusement toutes celles qui suivent** — le bloc entier cesse de s'exécuter. Or deux
  déréférencements ne sont pas gardés : `const navbar = document.getElementById('navbar')` suivi de
  `majNav()`, et `const zone = t3.closest('.hero')` suivi de `zone.addEventListener`. Les deux sont
  placés EN AMONT de la commande d'accessibilité de la bande partenaires (le seul arrêt possible sur
  téléphone, posé le 06/09) et de TOUTE la lightbox. Rien ne casse aujourd'hui, les éléments existent sur
  les 5 pages ; le problème est l'ordre, qui met le plus fragile devant le plus important. Remède
  possible : deux gardes, ou couper le bloc en plusieurs `<script>` pour que la casse reste locale.
- [x] (16/11 : caduc, la lightbox a disparu avec la v3) **Lightbox : deux tableaux indexés ensemble mais construits différemment.** `vues` est bâti par
  `.map(...).filter(Boolean)`, qui SAUTE toute figure sans `<img>` dans son `.frame` ; il est ensuite
  indexé par le rang de `figures`, qui, lui, ne saute rien. Aujourd'hui 6 figures pour 6 vues, tout est
  aligné. Le jour où une figure de galerie n'a pas d'image, toutes les suivantes ouvrent la MAUVAISE
  photo et portent la mauvaise légende dans leur `aria-label` (et la dernière lève une exception sur
  `vues[i].legende`). Remède : construire les deux listes dans la même passe.
- [ ] **Le même code recopié sur 5 fichiers.** La ligne de course et la bascule de la barre de nav sont
  identiques sur les 5 pages, les reveals sur 3, le bandeau sur 2. Aucune divergence trouvée aujourd'hui
  (comparaison au caractère près), mais chaque correctif futur est à appliquer cinq fois, et le seul
  fichier JS externe du site (`assets/js/reflexes.js`, sur la 404) prouve que le socle existe déjà.
  À arbitrer : un `assets/js/socle.js` économiserait ~4 Ko de HTML mais ajoute une requête.
- [x] (16/11 : caduc, plus de compteurs) **Compteurs : repli sur `document.body`.** `new IntersectionObserver(...).observe(blocs[0] || document.body)`
  — si `.chiffres .num-outline` venait à disparaître, l'observateur se poserait sur `<body>` et
  `compte()` ferait un `parseInt` de tout le texte de la page. Sans effet visible (le garde `if (!fin)`
  rattrape), mais le repli ne veut rien dire : il vaudrait mieux ne rien observer.
- [x] (16/11 : corrigé, commit d29177b, les entrées attendent `prerenderingchange`) **Speculation Rules : ce qui tourne AVANT la visite.** Les 5 pages déclarent
  `prerender` en `eagerness: moderate` sur `/*` : la page préchargée exécute tout son JavaScript avant
  que le visiteur n'y arrive. L'intro s'en protège explicitement (`document.prerendering`), mais les
  compteurs de la bande chiffres, eux, sont déclenchés par un IntersectionObserver et peuvent avoir
  terminé leur montée hors écran — le visiteur arriverait alors sur des nombres déjà posés, sans
  l'animation de tableau de bord. À mesurer un jour de dimension adaptée (le prérendu ne se pilote pas
  facilement en CDP : il faut une vraie navigation depuis une page qui déclare la règle).

### Constats de l'audit RENDU À TOUTES LES LARGEURS n°2 du 02/11 (5 pages x 11 largeurs, 320 à 1680)

Mesures automatiques (débordement réel hors ancêtres qui rognent, étendue du texte des titres par
`Range`, ratios, résolution RÉELLE des fichiers servis, cibles tactiles, console et réseau) sur les 55
combinaisons, puis captures fenêtre par fenêtre regardées en 320, 600 et 1024, et contrôle des
gouttières (tout texte à moins de 14 px d'un bord) de 320 à 390.
- [x] **« Le volant se transmet » à 8 px des bords à 320** (1 px au début de l'écartement, 11 px à 360).
      Corrigé : `--t: min(1.6rem, calc((100vw - 32px) / 13.8))`, la ligne « se transmet » mesurant 13,8 em
      au début de l'animation. 390 et plus inchangés (25,6 px).
- [x] **Pied des 5 pages sous 360 px : la 6e icône (Facebook) seule sur une 2e ligne** (6 x 42 + 5 x 10 =
      302 px pour 282 utiles à 320). Corrigé : 40 px et 6 px d'écart sous 360 px, une ligne à 320 et 340.
- [x] **Page pilote de 600 à 700 px : les versions portrait `-p` (737 à 860 px de large) sont servies à
      une largeur qui en demande 1 150 à 1 200 en DPR 2** (frise et portrait du hero, 72 à 75 % de la
      résolution utile). Plage rare (petites tablettes, téléphones en paysage). À faire depuis les
      ORIGINAUX du T7 (démonté ce jour) : une 2e taille `-pl` ~1 300 px en `srcset` des sources
      `max-width: 700px`, en AVIF seulement si le poids le justifie.
      FAIT le 03/11 (commit 794011c) : mesuré, le manque commençait dès 481 px (0,53 à 0,94 de 481 à 700).
      Versions `-pl` (1 360 px, hero 1 302 px = plafond de l'original) pour le hero, Caterham, FEED et
      karting, servies de 481 à 700 px en `srcset` w + `sizes="calc(100vw - 24px)"` ; sous 480 px le
      `-p` reste seul (téléphones DPR 2 et 3 inchangés, vérifié). Résultat 0,93 à 1,49. Reste sous 1 :
      `frise-2015` (original de téléphone 3 552 x 2 000, cadre plafonné à 980 px : +14 % pour +68 Ko,
      écarté) et `pilote-simu` (voir l'item suivant).
- [x] **Photos de la frise en `object-fit: cover` sur grand écran** (FAIT le 06/11, commit 3e2e647, voir Journal) : `frise-2015` (1 600 px) en demande
      2 560 à 2 830 de 768 à 1680 en DPR 2, `pilote-simu` (1 400) 2 070 à 2 830, `frise-kart` 2 160. Les
      recadrages sont voulus ; à traiter avec l'item précédent si les originaux le permettent.
      03/11 : les 6 ORIGINAUX sont retrouvés (appariement SIFT sur les 1 129 photos du T7, script
      `trouve_originaux.py` archivé dans `Communication/Etalonnage site/`) : hero = FEEDRACING/…/DSC02744.jpg
      (4 240 x 2 832), Caterham = Caterham/TEST DAY/IMG_2163.HEIC (4 032 x 3 024), simu = Photos
      Simulateur/GPI Photo/IMG_1189.JPG (3 024 x 4 032), FEED = FEEDRACING/…/DSC01929.jpg, karting =
      LIGUE CHATEAU GAILLARD/CLY_2199.JPG (5 184 x 3 456), 2015 = Volant Bronze Actua/WP_20150828_009.jpg
      (3 552 x 2 000). Mesures DPR 2 de 768 à 1680 : `pilote-simu` 0,49 à 0,94, `frise-2015` 0,56 à 0,63,
      hero 0,71 à 0,89, FEED 0,71 à 0,93, karting 0,74. Une 3e taille en `srcset` w ne coûterait qu'aux
      écrans Retina. ⚠️ `pilote-simu` publié est un DÉTOURAGE sur fond bleu nuit uni : une LUT globale
      (écart 7,7/255) et un suréchantillonnage guidé (halos autour des cheveux, peau bleuie) ont été
      essayés et REJETÉS le 03/11 ; il faut un masque (alpha tiré du `-p`, affiné sur l'original) puis
      l'étalonnage appris sur le seul sujet.
- Réfutés : `a.titre.couvre` de la revue à 24 px de haut (lien étiré par `::after` sur toute la ligne) ;
  « 404 » géant à 11 px du bord (débordement voulu et commenté) ; bande vide de ~250 px sous LinkedIn
  dans le bandeau de fin de l'accueil sur téléphone (réservée aux traces `lignes-fin`, réglage du 06/10).
- 0 débordement, 0 titre rogné, 0 erreur console, 0 requête en échec, 0 ratio faux sur les 55 vues.

### Constats de l'audit RENDU À TOUTES LES LARGEURS du 24/09 (5 pages x 11 largeurs, 320 à 1680, après la refonte v3)

Premier audit de rendu du nouveau squelette (la v3 n'avait été vérifiée qu'en 1280 et 375). Méthode :
protocole DevTools, défilement pas à pas, mesures à chaque vue (débordement réel en tenant compte des
ancêtres qui rognent, texte plus large que sa boîte, étendue du TEXTE des titres par `Range`, polices
sous 12 px, cibles tactiles sous 24 px, résolution réelle des images) puis captures regardées en 320,
390, 768, 1024, 1280 et 1680.
- [x] **Accueil à 320 : hero et Caterham Academy rognés à droite** (« Cap sur la », « Caterham », le
      texte, « Voir le parcours », « La Caterham », les chiffres). Cause : une piste de grille `1fr`
      vaut `minmax(auto, 1fr)`, elle prend la largeur min-content des titres en `nowrap` et pousse tout
      le bloc hors de l'écran. Corrigé : `minmax(0, 1fr)` + titres plafonnés en vw (7,6vw et 6,5vw).
- [x] **« Le volant se transmet » chevauchait le récit sous 900 px** (320 à 900) : le récit était placé
      à `15vh + 3.4em` sans lien avec la hauteur réelle du titre. Corrigé : le titre prend une variable
      `--t`, le récit se cale à `15vh + 2 x --t + 26px`, titre en `nowrap`, écartement de l'animation
      réduit à .06em sur mobile (à .2em il sortait de l'écran).
- [x] **Accueil de 901 à 1279 : montage minuscule** (270 px de large à 1024, un grand vide à droite) :
      la colonne de texte gardait ses 640 px. Corrigé : colonne à `max(420px, 41vw)` sur cette plage,
      1280 et plus inchangés (regardé).
- [x] **Page pilote à 320 et 360 : « Thomas » et « Le parcours » sortaient de l'écran.** Corrigé en vw.
- [x] **Année de la carte 2026 qui débordait de sa plaque or à 1024 et 1280.** Corrigé : la plaque est
      un conteneur (`container-type: inline-size`), l'année plafonnée à `19.5cqi` (repli sans cqi gardé).
- [x] **Photos de la frise et du hero pilote floues sur téléphone** (32 % à 82 % de la résolution utile) :
      les cartes pleine hauteur recadrent une photo paysage en tranche portrait, et `sizes="96vw"` faisait
      choisir la version 800 px. Corrigé : versions `-p` recadrées en portrait (même centre que le
      `cover`, même étalonnage, depuis les originaux) servies sous 700 px : 0,94 à 1,17 de la
      résolution utile, 19 à 78 Ko en AVIF.
- [x] **Lien « Mentions légales » du pied de page : cible de 19 px de haut** (5 pages). Passé à 25 px.
- [x] (FAIT le 06/11 : `sizes` recalé sur le besoin réel, karting 1,72 à 1280 en DPR 1) À 1280, la carte karting prend `frise-kart-m` (800 px) pour un besoin de 931 px (0,86) : passer
      son `sizes` à 73vw coûterait 78 Ko de plus pour 14 %, laissé en l'état.
- RAS : 0 erreur console, 0 requête en échec, 0 débordement horizontal sur les 55 combinaisons ; les
  emblèmes de fond de contact, mentions et 404 sortent du cadre exprès (rognés), le 404 géant déborde
  de sa colonne exprès (commentaire en place) ; les liens de revue de presse font 24 px (lien couvrant).

### Constats de l'audit de COHÉRENCE DE LA DA du 24/10 (5 pages, 1280 + 390, fenêtre par fenêtre, après la v3)

- [x] Bandeau de fin de contact.html à angles droits, seul aplat marine du site sans biseau : biseau du portique (16 px).
- [x] Ligne légale du pied décalée de 4 à 5 px entre sa moitié Inter et sa moitié Bebas : `align-items: baseline`.
- [x] DA-TPRACING.md en retard sur le site à propos du vert (il signe l'héritage sur les deux pages) : règle réécrite.
- [ ] **QUESTION THOMAS** : « avec nous » en or à la fin de deux titres consécutifs de l'accueil (partenaires, clôture).
- Réfutés avec motif (voir Journal du 24/10) : double monogramme du pied mobile (04/09), bouton or du hero à côté de
  celui de la nav (hero v3 validé), aplats colorés des cartes de la frise (code couleur v3 validé).

### Constats de l'audit PERF du 06/11 (mesure sur la prod, 5 pages)

Corrigé le jour même, voir Journal. Restes de faible valeur, à faire seulement s'ils tombent sur la route d'un autre chantier :
- [x] `frise-caterham-volant` et `frise-kart-gold` : FAIT 11/11 (commit 2ada1bc). Mesure corrigée : en `cover`, le besoin réel à DPR 1 est de 354 à 603 px (et non 331/396, qui étaient les boîtes), donc une taille 600w (et non 540w) : 27 et 29 Ko AVIF au lieu de 49 et 61, ratio ≥ 1,04 à toutes les largeurs DPR 1. Reste connu : à DPR 2 desktop, 0,75 à 0,93 (le 900 publié est le plus grand fichier existant ; originaux sur le T7).
- [x] `pilote-simu` : FAIT 11/11 (commit 2ada1bc). Mesuré : le `sizes` 96vw était JUSTE (boîte 744 px à 768 = 97vw) ; le vrai défaut était le trou entre 1400w et 2800w. Ajout d'une taille `-l` 2000w (110 Ko au lieu du `-xl` 139 Ko) de 768 à 1024 DPR 2 et à 1680 DPR 1. Et le `-pl` 1360w qui manquait (0,64 à 0,94 de 481 à 700 DPR 2 → 1,01 à 1,49), sans original : le cadre du `-p` est retrouvé DANS le `-xl` par SIFT (x 484-2314, y 0-3734, échelle 2,128), écart au `-p` < 1,2/255 une fois réduit. `frise-2015` n'a pas de `-pl` possible : le `-xl` (2600 px) n'offre pas plus de pixels que le `-p` sur ce cadre portrait, limite de la photo source de 2015.
- [ ] `contact-tete` desktop sans `srcset` (ratio 2,5 à 1280 DPR 1, 37 Ko) : le `-m` a un autre cadre, il faudrait une 3e taille au cadre desktop. Gain faible.
- [ ] Longue tâche de 359 ms vue une fois sur mentions-legales (téléphone, CPU x4) : à revérifier.

### Constats de l'audit PERF du 16/09 (5 pages, poids réel modélisé selon la sélection du navigateur)

Dimension pas auditée en profondeur depuis le 08/08 (5 semaines). Le rig habituel (mesure au
`getBoundingClientRect` + Resource Timing dans le pane) s'est révélé cassé sur DEUX points nouveaux
ce jour-là, contournés avant de conclure quoi que ce soit :
- `window.innerWidth` reste à **0** dans le pane top-level même après un `preview_start` réussi et un
  chargement complet → un audit de ratio d'image y renvoie des faux positifs énormes (un logo nav
  mesuré à ratio 5,4 alors qu'il est conforme, `max-width:100%` s'effondrant sur un conteneur sans
  largeur). Contournement repris du 05/08 : page-cadre `_cadre.html` avec une **iframe à largeur
  explicite** (1280 puis 390), non commitée, servie depuis le même serveur que le site pour rester
  same-origin.
- **Nouveau piège, jamais noté avant** : même dans cette iframe correctement dimensionnée et
  same-origin, `PerformanceResourceTiming.transferSize` reste bloqué à 300 (une valeur fixe, pas une
  vraie mesure) et `encodedBodySize` retombe à 0 pour une bonne partie des entrées, alors qu'un
  `fetch()` direct sur le même fichier dans la même page renvoie le bon `content-length` (vérifié sur
  `heritage-1980.avif`, 40 771 octets réels contre 0 rapporté par l'API de timing). La Resource Timing
  API est donc **inutilisable pour peser une page dans ce rig**, y compris en same-origin ; il faut
  peser autrement.
- Méthode de repli qui a marché : **réimplémenter en Python la sélection réelle du navigateur** —
  préférence AVIF, résolution de l'attribut `sizes` (règles `(max-width:Npx) Xvw` évaluées contre le
  viewport visé), choix du candidat `srcset` juste au-dessus de la cible DPR2, et évaluation des
  `<source media>` de la balise vidéo — puis lire la taille réelle sur disque de SEULEMENT les fichiers
  qu'un navigateur téléchargerait à cette largeur. Recoupé avec les en-têtes de PROD (curl
  `Accept-Encoding: gzip`) pour convertir HTML/CSS en poids de transfert réel (police/image déjà
  compressées, gzip ne s'y applique pas).

Résultat, RIEN À CORRIGER (site sain) :
- **Chemin critique (avant tout scroll) à 1280 px** : `index.html` 22,3 Ko de transfert réel (gzip,
  mesuré en prod contre 83 Ko de source) + CSS 14,1 Ko gzip (partagé, mis en cache dès la 2e page) +
  3 polices woff2 déjà compressées (35+13+47 Ko) + emblème 3D préchargé (fetchpriority=high) + logos
  nav/pied. `pilote.html` a bien son image de hero en `fetchpriority="high"` sur l'`<img>` (contrôlé
  ligne 454, posé le 27/07, toujours en place).
- **Poids si le visiteur scrolle tout l'accueil (hors vidéo)** : environ 940 Ko à 1280 px et 830 Ko à
  390 px, réparti sur ~15 photos réelles + le collage origines — cohérent avec les corrections du 08/08
  et rien de neuf n'a fait grossir ce total depuis (dossier `assets/video/` toujours à 5,4 Mo pour les
  2 variantes, aucun fichier orphelin trouvé par comparaison HTML/CSS ↔ disque).
- **Vidéo galerie inchangée** : `sera-roulage.mp4` (3,99 Mo, 720p) et sa variante `-480` (1,49 Mo) —
  toujours en `preload="none"`, ne se chargent qu'à l'approche ou au clic, comme réglé le 27/07 et
  08/08.
- **Ratios d'image (hors `object-fit:cover`) mesurés correctement cette fois (iframe 1280 et 390)** :
  tous ≤ 2,4× la cible DPR2 (le pire cas, `logo-secondaire-blanc.png` en mobile, est à 2,38 pour un
  fichier de 12 Ko — écart négligeable, non retouché).
- **Compression HTTP en prod vérifiée** : `content-encoding: gzip` confirmé sur `index.html` et
  `styles.css` (curl avec `Accept-Encoding`), donc le chemin critique texte est déjà compressé côté
  GitHub Pages ; rien à activer, GitHub Pages ne permet de toute façon aucun en-tête personnalisé.
- **`styles.css` non minifié (1207 lignes commentées)** : écarté volontairement — le gain réel
  au-dessus du gzip est faible (les commentaires compressent déjà très bien) et minifier casserait le
  mode de travail de cette routine, qui édite ce fichier à la main chaque jour avec des commentaires
  qui documentent le pourquoi de chaque règle.

## Règles (rappel pour la routine)

Charte : marine #1E2635, or #D49726, blanc #F6F7FC, rouge #C13221, vert #3E836E (micro-accent).
Typos : Korataki (titres) / Bebas Neue Pro (labels) / Inter (texte). Pas de tiret ni point médian décoratif.
Pas de crédit photo (sauf mention Thierry Chomel en place). Ne jamais supprimer google42175aef89d3ae74.html.
Icônes réseaux au footer de toutes les pages (LinkedIn = asso sur les pages asso, perso sur pilote.html) ;
feed Insta et chips réseaux du hero seulement sur pilote.html.
Numéro pilote : 47 uniquement. Vérifier desktop 1280 + mobile 375 + console avant push.
Titre ou bloc découpé en morceaux (`<span>` en block, `<b>` + `<span>`, flex, `<br>`) : TOUJOURS un espace
dans le source entre deux morceaux, sinon Google et les lecteurs collent les mots (« Cap sur laCaterham »,
vu dans les résultats le 07/10). Sonde : parcourir le DOM, pour chaque paire de nœuds voisins dont l'un
n'est pas `display:inline`, signaler fin de lettre/chiffre collée à un début de lettre/chiffre ; prouver
l'innocuité visuelle par la géométrie des éléments avant/après (les captures pixel ne sont pas déterministes).
Élément observé par un IntersectionObserver (`.rvl`, section d'une clôture) : JAMAIS de `clip-path` qui le
rogne à 100 % (ni à 1 px : ratio 0,0009 < seuil .15), Chrome ne le signale pas et il reste invisible. Balayer
par `mask` (le masque ne compte pas dans l'intersection) ou observer un parent. Et `img.decode()` peut refuser
une image saine (course `loading="lazy"` + même fichier en CSS) : un refus se vérifie par `complete/naturalWidth`.

## Journal

- 2026-12-13 (routine, AXE C : veille par captures, angle neuf **LE LIEN DANS LE TEXTE** ; les jours précédents : B le
  12/12, B le 10/12, A le 09/12, C le 08/12). T7 monté, À JOUR. 15 sites tentés, 6 exploitables (GOV.UK, FIA,
  24h-lemans.com, Hodinkee, FIA WEC, FIA Karting) en 1280/390, repos + survol, crops zoomés + styles calculés.
  **Corrigé le jour même (commit 899bf62, EN LIGNE)** : les liens du texte de mentions-legales.html et de contact.html
  passaient au survol en texte or sur clair (2,38:1) ; désormais le texte reste marine et le filet or passe de 1 px à
  60 % à 3 px plein (geste vu chez GOV.UK, dit avec notre filet or), transition coupée en mouvement réduit. Vérifié au
  rendu local 1280/375 (repos et survol) puis en prod : build `success`, marqueur présent sur les 2 pages, accueil 200.
  Laissé : la grande adresse de contact.html passe encore en or au survol (point focal, à regarder à froid). Écartés :
  liens en gras (Le Mans), couleur seule sans trait (FIA), trait en dégradé de fond (Hodinkee). **SEO** : modif CSS
  seule, aucun texte, titre ou balisage touché ; `lastmod` du sitemap laissé (contenu inchangé). RAS. Prochain run :
  A ou B (passe SEO hebdo vers le 19/12).

- 2026-12-12 (routine, AXE B : audit, dimension **SEO TECHNIQUE + résultats Google réels + Search Console**, la passe
  SEO hebdomadaire (dernière le 06/12 bis) ; les jours précédents : B le 10/12, A le 09/12, C le 08/12, pas de run le
  11/12). T7 monté, À JOUR. **Aucune modif du site**, journal seul. **Technique (5 pages)** : titles uniques (27 à 65
  caractères), descriptions uniques (102 à 148), 1 h1 par page, aucun saut de niveau, 0 image sans alt sur 56, 0
  cadratin, canonical sur les 4 pages indexables, 404 en `noindex, follow`, JSON-LD valides (SportsOrganization,
  WebSite `name` « TPRacing » + `alternateName`, WebPage, ProfilePage + Person, ContactPage, 2 BreadcrumbList),
  `og:site_name` « TPRacing », sitemap et llms.txt cohérents (le changement de contact.html du 09/12 = bouton posé par
  JS, `lastmod` laissé au 02/12). **Prod** : 5 pages en 200 sous l'agent Googlebot (0,18 à 0,35 s), sitemap 200
  `application/xml`, robots et llms.txt 200, page inexistante en 404, build `built` sur 5a03593. **Search Console**
  (Chrome connecté, lecture seule) : 3 mois = 9 clics, 103 impressions, CTR 8,7 %, position 7,5 (stable) ; requêtes
  « tp racing » 5 imp., « tpe racing » 3, « papone » 3, « tpracing » 1, plus les 4 requêtes parasites « site:github.io
  amazon » ; sitemap TOUJOURS « Impossible de récupérer » (dernière lecture 23/11, aucune tentative depuis) ; l'URL
  directe de l'outil d'inspection renvoie une 404 Google (il faut passer par la barre de recherche, non fait en lecture
  seule). **Google réel** : « site: » → les 4 pages, **pilote.html toujours avec l'ancien titre « Thomas Papone -
  Pilote | TPRacing » et la description d'avant le 23/11** (7 semaines sans exploration) ; nom de site toujours
  « GitHub » sur les 4 résultats ; « TPRacing » → accueil 1er (description du 02/12 reprise), puis l'homonyme moto
  Tom Provost, Pappers, LinkedIn asso, Gazette, Vidasso ; « Thomas Papone » → accueil 1er, images du Progrès, LinkedIn
  perso, MyCitee, LinkedIn asso : **pilote.html n'apparaît pas sur le nom du pilote**, l'accueil prend la place.
  Constat : le nom de site « GitHub » vient très probablement de l'hébergement sur un sous-domaine partagé
  `github.io` (le balisage WebSite est correct depuis le 30/11) ; seul un domaine propre le réglerait (tpracing.fr
  libre, rien acheté, décision de Thomas). **Alpes IS** : alpes-is.com de nouveau en 200 (avec et sans www), item du
  backlog coché, lien gardé. Fausse piste écartée : remonter le `lastmod` de pilote.html pour forcer une exploration
  (sitemap illisible par Google, et dater un changement qui n'existe pas). SEO : passe faite, RAS côté code.
  **Questions à Thomas (rappel groupé, inchangées)** : (a) « Demander une indexation » de pilote.html dans Search
  Console (titre du 23/11 jamais vu, absente sur « Thomas Papone ») ; (b) supprimer puis renvoyer `sitemap.xml` dans
  Search Console ; (c) correctif CSS prêt pour « Les derniers posts » sous 721 px ; (d) un domaine propre (tpracing.fr)
  remplacerait « GitHub » comme nom de site dans Google. Prochain run : A ou C.

- 2026-12-10 (routine, AXE B : audit, dimension **ACCESSIBILITÉ**, n°4, la plus ancienne de la rotation (15/11) ; les
  jours précédents : A le 09/12, C le 08/12, B le 07/12). T7 monté, À JOUR. **Aucune modif du site**, journal seul.
  Harnais Playwright (Chrome système, route tp.local) + axe-core 4.10.2 (WCAG 2.0/2.1/2.2 A et AA + bonnes pratiques)
  après défilement complet, parcours Tab complet, puis mouvement réduit, sur les 5 pages en 1280, 390 et 320.
  **Sain** : 0 erreur console, 0 animation en cours sous `prefers-reduced-motion` (15 vues), parcours Tab de
  42/35/24/23/22 arrêts en 1280 (inchangé depuis le 15/11), anneau visible à chaque arrêt. Les 3 focus vus « hors
  écran » (« Soutenir la saison », « Le volant se transmet », première vignette Insta) = défilement doux en cours,
  en place à 1,5 s. Cibles sous 24 px = liens dans le texte des mentions et de contact (exception « en ligne » du
  2.5.8). Alertes contraste de « Le volant / se transmet » = titre lu avant sa révélation au scroll (mesuré au milieu
  de la section : opacité 1, 0 violation, 1280 et 390), artefact déjà noté le 15/11. **Nouveautés depuis le 15/11
  contrôlées** : bouton « Copier l'adresse » (contact.html, en https routé) atteint au Tab, anneau or + marine net
  autour du texte, Entrée = presse-papiers exact, « Adresse email copiée dans le presse-papiers » dans le `role=status`,
  libellé visible « Adresse copiée » (1280 et 375) ; fond photo de la 404 en contraste forcé clair et sombre : Chrome
  retire la photo, texte et boutons lisibles, logo dans la bonne version. **Reste, inchangé** : l'or sur clair de
  « avec nous » (2,37:1, titre large) et de « Le volant, lui, se transmet. » sous la 404 (2,37:1, 15 px), toujours la
  question du 15/07 à Thomas. SEO : RAS (rien de modifié). Prochain run : A ou C (passe SEO hebdo vers le 13/12,
  relire alpes-is.com le 14/12).

- 2026-12-09 (routine, AXE A : finition, pas d'axe A depuis le 29/11 ; les jours précédents : C le 08/12, B le 07/12, B
  le 06/12 bis). T7 monté, À JOUR. **Passe visuelle** des 5 pages écran par écran (scroll réel, 1280 et 390, harnais
  `cap/cap.py` du scratchpad) : rien de cassé ; le décalage vu dans la dernière rangée du mur des partenaires était
  l'apparition en cours (mesuré après 5 s : 19 cases alignées à 118 px). **Fait (commit e6a0d67)** : bouton « Copier
  l'adresse » sous l'email de contact.html (moitié actionnable de l'idée de la veille 21/07), utile quand le lien
  mailto n'ouvre rien (webmail sans messagerie installée). Caché sans JS ou hors contexte sécurisé, repos = carré
  biseauté or, copié = pastille damier + « Adresse copiée » pendant 2,6 s, annonce lecteur d'écran par un
  `role=status` masqué, repli sur le mailto si l'écriture échoue. Vérifié en local (https://tp.local routé, droits
  presse-papiers) à 320, 375, 1000 et 1280 : presse-papiers = l'adresse exacte, aucun débordement nouveau ; EN PROD (workflow Pages `success`, marqueur
  présent) testé au clic en 1280 et 375 : adresse copiée, 0 erreur console. Écartée : la flèche à deux pointes d'Alpine (signe étranger au vocabulaire). SEO : RAS (texte ajouté par JS
  seulement, title, description, JSON-LD et sitemap inchangés). DA enrichie (entrée du 09/12). Prochain run : B ou C
  (passe SEO hebdo vers le 13/12, relire alpes-is.com le 14/12).

- 2026-12-08 (routine, AXE C : veille par captures, angle neuf **LA PAGE 404** ; les jours précédents : B le 07/12, B
  le 06/12 bis, C le 06/12). T7 monté, À JOUR. 10 sites sur une URL inexistante en 1280 et 390 (McLaren, Williams,
  Aston Martin, Norris, Leclerc, Piastri, Prema, Tony Kart, Kart Republic, Ressence), Birel et Lusion inexploitables.
  Constat : les 3 meilleures 404 posent du réel derrière leur chiffre (photo du pilote, pneu, casque 3D), notre 404
  n'avait aucune photo. **Fait (commit 1061062)** : fond photo de 404.html = le kart n°47 de Thomas roues sur le vibreur
  (IMG_3486 du 09/03/2024, original retrouvé par signature), duotone marine très bas, voile `--voile`, AVIF/WebP desktop
  1600 (43 Ko) et mobile 780 (24 Ko) via `image-set()` avec repli WebP ; le casque tombe derrière le 404 outline or.
  Vérifié en local (route tp.local) à 320, 390, 1280 et 1680 : pas de débordement nouveau, seule « erreur » console =
  le statut 404 voulu de la page, texte blanc à 7,4:1 minimum sur la photo ; le test de réflexes en dessous est
  intact. Fausse piste écartée : la photo du n°20 sous la pluie (le 20 se lisait, seul le 47 se met en avant). SEO :
  404.html reste `noindex, follow` et répond 404 (Williams et Aston Martin servent la leur en 200, soft 404) ; titre,
  description et sitemap inchangés, RAS. DA enrichie (entrée du 08/12). Prochain run : A ou B (passe SEO hebdo vers
  le 13/12, relire alpes-is.com le 14/12).

- 2026-12-07 (routine, AXE B : audit, dimension **LIENS INTERNES ET EXTERNES**, n°5, pas auditée depuis le 18/11 ; les
  jours précédents : B le 06/12 bis, C le 05-06/12, B le 04/12). T7 monté, À JOUR. **Aucune modif du site**, journal
  seul. **Inventaire** : 5 pages, 37 URL externes (dont 7 vers le site lui-même), 309 références internes (HTML,
  `srcset`, `url()` de styles.css, chemins de reflexes.js, icônes du webmanifest, liens de llms.txt et du sitemap).
  **Sain** : 0 asset manquant, 0 ancre cassée (le seul « manquant » de styles.css est le `url(%23n)` interne au SVG
  du grain, faux positif), tous les `target="_blank"` portent `rel="noopener"`, 3 cartes OG présentes et servies en
  200. Prod : 5 pages, sitemap, robots, llms.txt en 200, page inexistante en 404, build `built` sur 7044200.
  Externes : 16 des 17 sites partenaires liés en 200 avec le `<title>` de l'entreprise ; Midas 403 à curl et en
  headless (Akamai) mais ouvert dans le Chrome connecté (115-117 rue Sully, inchangé) ; les 2 articles du Progrès et les
  5 posts Instagram en 200 ; LinkedIn asso 200, LinkedIn perso (999 à curl) ouvert dans le navigateur ; Facebook 400
  anti-robot connu ; YouTube, TikTok, Twitch 200 ; pages GitHub des mentions 200. GPI toujours « Site non publié »
  Webador, les 4 tuiles sans lien restent sans lien. **Constat neuf** : `alpes-is.com` (tuile Alpes Industries
  Services) répond **500 « Error establishing a database connection »** (WordPress), avec et sans www, en curl comme
  dans le Chrome connecté ; le site était sain le 18/11 et Wayback le montre en 200 jusqu'au 10/08. Panne d'hébergement
  probable et passagère : lien GARDÉ, à relire au prochain run (voir backlog). SEO : `lastmod` relus, cohérents (le seul
  changement de pilote.html depuis le 23/11 est un retour à la ligne, texte identique), llms.txt à jour, RAS.
  Prochain run : A ou C.

- 2026-12-06 bis (routine, AXE B : audit, dimension **SEO TECHNIQUE + résultats Google réels + Search Console**, la
  passe SEO hebdomadaire annoncée (dernière le 30/11) ; derniers axes C 06/12, B 04/12, C 03/12). T7 monté, À JOUR.
  **Aucune modif du site**, journal seul. **Technique (5 pages)** : titles et descriptions uniques (27 à 65 et 102 à
  148 caractères), 1 h1 par page, hiérarchie sans saut, 0 image sans alt, 0 cadratin, canonical sur les 4 pages
  indexables, 404 en `noindex, follow`, 7 blocs JSON-LD valides, sitemap (lastmod 02/12 et 23/11) et llms.txt à jour ;
  prod : 5 pages en 200 sous l'agent Googlebot, sitemap 200 `application/xml`, robots et llms.txt 200, build `built`
  sur 8f893ba. **Search Console** (Chrome connecté, lecture seule) : 4 pages sur 4 indexées, 0 problème sur 90 jours ;
  3 mois = 9 clics, 104 impressions, CTR 8,7 %, position 7,5 (« tpracing » 1 clic position 4,8, « tp racing » 6,2,
  « papone » 43,3, plus 4 requêtes parasites « site:github.io amazon » d'un tiers, sans effet) ; Core Web Vitals : pas
  assez de trafic pour des données terrain (attendu) ; sitemap TOUJOURS « Impossible de récupérer » (dernière lecture
  23/11) ; **pilote.html toujours pas réexplorée depuis le 25/10** (Google affiche encore l'ancien titre « Thomas Papone
  - Pilote | TPRacing » et la description d'avant le 23/11). **Google réel** : « TPRacing » → accueil 1er AVEC liens
  annexes (Contact, Mentions légales), puis un homonyme moto (Tom Provost, « TP Racing ») sur Instagram et Facebook,
  Pappers, LinkedIn asso ; « Thomas Papone » → accueil 1er, images du Progrès, LinkedIn perso, MyCitee, Kartcom ;
  « site: » → les 4 pages ; « pilote karting Lyon » (circuits locaux) et « Caterham Academy France pilote » (Caterham)
  → nous absents, attendu, aucun contenu à forcer. Nom de site affiché : toujours « GitHub » (changement du 30/11 pas
  encore repris, à relire à la prochaine passe). Fausse piste écartée : réécrire les ancres « Le pilote » / « Voir le
  parcours » en ancres à mots-clés, le contexte de la page suffit et ce serait du texte visible changé pour rien.
  SEO : passe faite, RAS côté code. **Questions à Thomas (rappel groupé de la semaine)** : (a) cliquer « Demander une
  indexation » pour pilote.html dans Search Console (6 semaines sans exploration, titre du 23/11 jamais vu) ? (b) sitemap
  bloqué : supprimer puis renvoyer l'entrée `sitemap.xml` ? (c) correctif CSS prêt au backlog pour « Les derniers
  posts » sous 721 px (case vide), à valider. Prochain run : A ou C.

- 2026-12-06 (routine, AXE C : veille par captures, angle neuf **LE MENU SUR TÉLÉPHONE** ; les jours précédents : B le
  04/12, C le 03/12, B le 02/12 ; backlog A toujours sans item disponible sans Thomas). Run commencé le 05/12 sur un clone
  du scratchpad (T7 absent), repris le 06/12 après une coupure réseau, T7 revenu entre-temps : `git pull` fait sur le T7
  (il avait 1 commit de retard), journal écrit et poussé depuis le T7. 6 sites en 390 (4 menus ouverts au clic, à 250 ms
  et 1,7 s) et 4 en 1280, puis la barre de TPRacing sur les 5 pages en 320 et 390. Constat : les 6 sites cachent tout
  derrière trois traits et ouvrent le même tiroir générique (liste en police de texte, moitié d'écran vide), Aston Martin
  y ajoute une photo floutée (glassmorphism), Manthey laisse passer la flèche de son carrousel par-dessus. Notre barre
  biseautée garde ses 4 destinations et l'appel « Devenir partenaire » visibles à 320 comme à 390, rien n'y déborde.
  **Aucune modif du site** : l'angle CONFIRME un choix existant, le menu repliable est écarté avec motif au backlog.
  DA enrichie (entrée du 06/12 : « tant que la barre tient, rien ne se replie »). SEO : RAS, aucun fichier du site touché
  (titres, JSON-LD, sitemap inchangés) ; la passe SEO de la semaine reste due au prochain run (B). Prochain run : B (SEO).

- 2026-12-04 (routine, AXE B : audit, dimension **PERF ET POIDS RÉELS**, la plus ancienne de la rotation (06/11) ; les
  jours précédents : C le 03/12, B le 02/12 ; backlog A toujours sans item disponible sans Thomas). Commit cd5e6a7, EN
  LIGNE (build `built`, « Inter secours » lu dans le CSS de prod). T7 non monté : clone du scratchpad, ⚠️ le T7 a au moins
  2 commits de retard, `git pull` à son retour. PageSpeed Insights refusé (quota anonyme du jour épuisé, 429) → labo
  maison sur la PROD : Playwright + Chrome, mobile 390 DPR 2 en 4G lente (150 ms, 1,6 Mb/s) et CPU x4, desktop 1350 sans
  bridage, 5 pages, chargement puis défilement complet. **Mesures** : mobile LCP accueil 3,06 s avec intro (1,30 s sans),
  pilote 1,74 s, contact 1,25 s, mentions 1,13 s, 404 1,38 s ; desktop LCP 0,28 à 0,45 s sauf l'accueil, 2,5 s, qui est
  l'intro des 5 feux (l'image de la voiture n'apparaît qu'après le départ ; sans intro 0,21 s) : VOULU, intro aimée, pas
  touché. Poids au premier écran : accueil 289 Ko mobile / 345 Ko desktop, pilote 264 / 350, pages légères 134 à 180 Ko ;
  après défilement complet : accueil 547 / 539 Ko, pilote 835 Ko / 1 Mo (frise et posts Insta, déjà calibrés le 06/11).
  TBT faible (≤ 191 ms en CPU x4, 0 en desktop). Requête sans URL de ~25 Ko sur les pages légères en mobile = le
  préchargement de l'accueil par les Speculation Rules : voulu. **Trouvé et corrigé : CLS 0,046 sur l'accueil mobile.**
  Tracé à 50 ms près : à l'arrivée d'Inter (~1,5 s), le paragraphe du hero passe de 3 à 4 lignes et pousse boutons et
  montage de 27 px. Corrigé par une police de secours `Inter secours` = Arial (ou Arimo/Liberation Sans) avec
  `size-adjust: 106.2%` (rapport de largeur mesuré dans Chrome sur les paragraphes des 4 pages, 1,062), `ascent-override
  91.22%`, `descent-override 22.71%`, `line-gap-override 0%` (métriques typo d'Inter). Contrôle sur 502 blocs de texte x 9
  largeurs (320 à 1440), chaque bloc cloné sur place en Inter, Arial et secours : 51 changeaient de nombre de lignes avec
  Arial, 5 avec le secours (longs paragraphes de mentions et contact à 320-390, coupure au pixel près). Prod après : CLS 0
  sur l'accueil mobile, avec et sans intro. **Fausse piste écartée** : bloquer les .woff2 pour simuler le secours ne
  prouve rien sur ce Mac, Inter y est INSTALLÉ (~/Library/Fonts) et Chrome le prend quand le @font-face échoue. Non
  fait : secours calés pour Korataki (Arial Black x 1,60, absurde en hauteur) et Bebas (Arial Narrow x 0,69) : aucun saut
  mesuré sur les titres, rien à corriger. SEO : RAS, changement purement CSS (titres, JSON-LD, sitemap inchangés) ; le
  CLS fait partie des Core Web Vitals, gain à relire dans Search Console à la passe SEO de la semaine. Prochain run : A ou C.
- 2026-12-03 (routine, AXE C : veille par captures, angle neuf **LE FOCUS CLAVIER** ; les jours précédents : B le 02/12,
  C le 01/12, B le 30/11 ; choisi parce que les audits d'accessibilité vérifiaient que le focus existe sans jamais le
  regarder comme un objet de DA). Commit f4cea42. 8 sites en 1280 et 390 (3 vues chacun) puis parcours Tab avec
  captures zoomées et styles calculés : seuls McLaren (contour papaya décalé de 4 px) et GOV.UK (aplat jaune + barre
  noire DANS l'élément) dessinent leur focus ; Williams 1 px quasi invisible, MING/Manthey/Tony Kart anneau bleu par
  défaut, Birel gris de survol, Lusion aucun focus. Même parcours sur les 5 pages de TPRacing (146 éléments, 0 erreur
  console). **Trouvé et corrigé** : les boutons biseautés avaient un anneau marine collé au bord qui, sur fond sombre
  (8 boutons sur 11), se fondait dans le fond (le bouton semblait rétrécir de 3 px) et s'interrompait aux coins coupés.
  Remplacé par un liseré intérieur biseauté de 2 px à 4 px du bord (`::before` + polygone évidé), marine sur or et
  blanc cassé, or sur marine ; vérifié sur les 11 boutons en 1280 et 375. **Écartés** : contour de marque à la McLaren
  (notre anneau deux tons le fait déjà), flèche ↗ qui franchit l'anneau (lue comme voulue). Laissé : `nav .nav-cta`
  (sur plaque blanche, lisible). DA enrichie (entrée du 03/12). SEO : RAS, changement purement CSS, titres, JSON-LD et
  sitemap inchangés (pas de `lastmod` à bouger, aucun texte modifié). Prochain run : A ou B.
- 2026-12-02 ter (routine, AXE B : audit, dimension **RENDU À TOUTES LES LARGEURS**, n°3, pas auditée depuis le 02/11 ;
  les jours précédents : C le 01/12, B le 30/11 ; choisie parce que le bug du mur des partenaires signalé par Thomas
  le jour même, 901-1279 px, était passé entre les 11 largeurs de l'audit n°2). Commit 0c92460, EN LIGNE (build
  `built`, marqueurs vus en prod). **Méthode durcie** : balayage tous les 40 px de 320 à 1680 + 375/390/414/768/1024/
  1366/1440 = 41 largeurs x 5 pages (205 mesures, ~8 s chacune en 3 process parallèles) ; NOUVEAU contrôle « enfant
  qui sort de sa boîte visible » (img, svg, texte dont le parent a fond, bordure ou clip-path et le dépasse de plus de
  2 px, parents `inline`/`contents` exclus), celui qui aurait attrapé le mur des partenaires ; plus débordement réel
  (rect rogné par les ancêtres qui coupent), texte coupé, texte à moins de 12 px d'un bord, chevauchement de lignes de
  texte, cibles tactiles, console. Puis captures écran par écran (scroll réel, pas de pleine page : elle vide les
  sections animées) à 680 et 1000 px, les deux largeurs jamais regardées. **Trouvé et corrigé** : (1) contact.html, le
  titre « Parlons de / votre projet » (« votre projet » insécable = 14,2 em) sortait de sa colonne de 901 à 1320 px
  (jusqu'à 80 px) et son T touchait le liseré or de la photo vers 1000 px ; le h1 gagne la moitié du recul de l'arête
  (4,5vw, il est plus haut que le pied) et son corps se plafonne à `(largeur dispo) / 14,4` : 33 px au lieu de 36 à
  1000, inchangé dès 1240 (41,6 px) ; vérifié 41 largeurs, 0 sortie, capture regardée à 920/1000/1160. (2) **20 espaces
  sécables avant « : ? ! »** sur les 5 pages (contact 6, mentions 7, accueil 3, pilote 3, 404 1) : à 1000 px deux
  lignes de contact.html COMMENÇAIENT par « : » ; passées en `&nbsp;` (convention déjà employée 7 fois sur l'accueil),
  par script limité au texte hors balises, `<script>`, `<style>` et commentaires (attributs alt et JSON-LD intacts).
  Mentions légales : les 3 dates au 02/12 (règle du 22/11, même pour un changement typographique). **Réfutés / laissés** :
  rognages de `.hero-404`, `.section.depart`, `.legal-tete`, `#contact` et `.cta-final-s` (décor géant voulu, déjà
  réfutés le 02/11) ; liens inline de 19-20 px de haut dans le texte (exception « en ligne » du critère 2.5.8) ;
  `a.titre.couvre` 24 px (lien étiré, réfuté le 02/11). Accueil et pilote : 0 constat automatique sur 82 mesures,
  rien à redire à 680 et 1000. **Reporté (section interdite à cette routine)** : sur pilote.html, « Les derniers
  posts » laisse le 3e post SEUL sur sa rangée avec une case vide à droite sous 721 px, donc sur TOUS les téléphones
  (voir constats, correctif prêt). SEO : `lastmod` de contact.html et mentions-legales.html au 02/12 ; titres, h1 et
  JSON-LD inchangés ; les insécables ne changent rien à l'indexation. Prochain run : A ou C.
- 2026-12-02 (hors routine, demande de Thomas, capture Safari fenêtre réduite : « les logos ne se réduisent pas avec »,
  commit c78bdfd). Mur des partenaires mesuré de 320 à 1680 : entre 901 et 1279 px les cases tombaient à 80-126 px mais les
  logos gardaient 112 px fixes (débordement jusqu'à 48 px sur la case voisine et sur l'emblème), et 7 px à 320. Corrigé :
  `max-width: min(112px, 100%)` (et `min(84px, 100%)` sous 900, `min(220px, 100%)` pour l'emblème), marge des cases en
  `clamp(10px, 1.25vw, 16px)`, colonne centrale en `clamp(200px, 26.5vw, 340px)` (elle restait à 340 px et écrasait les
  cases : 97 px au lieu de 80 à 901). Inchangé dès 1280. Vérifié 14 largeurs : 0 logo ni bouton hors de sa case ; avant/après
  regardé à 1000 et 1200 ; en prod : build `built`, marqueur vu. SEO : `lastmod` de l'accueil au 02/12, rien d'autre.
- 2026-12-02 bis (demande de Thomas : « enlève cette info inutile ») : « 4 présentes à chaque saison » retiré de la ligne
  de fidélité du mur ; reste « 18 entreprises depuis 2022 ». Regardé en 1280 et 390. SEO : aucun impact (chiffre absent
  du JSON-LD et de llms.txt).

- 2026-12-01 (routine, AXE C : veille par captures, angle neuf **LA GALERIE**, comment un site de course montre une série
  de photos ; derniers axes B 30/11, A 29/11, B 28/11). T7 NON monté → clone du scratchpad (le T7 aura des commits de
  retard : `git pull` à son retour). 4 sites capturés en 1280 et 390 (Williams, Akkodis ASP, Magnum, Gasly) + nos
  chapitres de pilote.html ; 5 adresses mortes ou hors sujet notées au backlog. **Trouvé** : chez Akkodis ASP la mosaïque
  éteint les cases de la diagonale de chaque 2 x 2 (`nth-child(4n+2)`, `(4n+3)` à `opacity: .35` sur noir, tout en
  `grayscale(100%)`) et forme un drapeau à damier fait de photos ; idée consignée, BLOQUÉE (le site n'a plus de galerie
  depuis la v3, en créer une = nouvelle rubrique). Validation : nos chapitres pilote font déjà le damier photo / aplat sans
  gouttière. Écartées : galerie en colonne étroite (Williams), tirage en situation (Gasly), passe-partout blanc (Magnum).
  **Aucune modification du site** (rien ne passe le test DA sans Thomas). DA enrichie (règle « une série se lit comme un
  damier »). SEO : rien modifié, RAS. **Question à Thomas** : une galerie « damier de photos » (cases éteintes en duotone
  marine, rallumées au survol) sur l'accueil ou la page pilote, ça vous intéresse ? Prochain run : A ou B.

- 2026-11-30 (routine, AXE B : audit, dimension **SEO TECHNIQUE + résultats Google réels + Search Console**, la
  passe SEO hebdomadaire (dernière vraie passe le 24/11) ; derniers axes A 29/11, B 28/11, C 27/11 ; commit af79f49).
  T7 monté, À JOUR. **Technique (5 pages)** : titles et descriptions uniques, 1 h1 par page, hiérarchie propre, 0 image
  sans alt (les 2 `<img>` relevés sont dans un commentaire du feed), canonical et `max-image-preview` en place, 404 en
  `noindex, follow`, JSON-LD valide, llms.txt à jour. **Search Console** (Chrome connecté, lecture seule) : 4 pages sur 4
  indexées, 0 problème sur 90 jours ; 28 jours = 3 clics, 29 impressions, position moyenne 9,7 (requêtes « tp racing »,
  « thomas racing developpement ») ; sitemap TOUJOURS « Impossible de récupérer » (envoyé le 23/11, jamais lu ; la page
  est pourtant servie en 200 `application/xml`, XML valide) ; inspection : accueil exploré le 21/11, **pilote.html pas
  réexploré depuis le 25/10** (son titre du 23/11 « Pilote de sport automobile » n'est donc pas encore dans Google).
  **Google réel** : « Thomas Papone » → accueil 1er puis images du Progrès ; « TPRacing Thomas Papone Racing » → accueil,
  pilote, LinkedIn, Kananas ; « site: » → les 4 pages, l'extrait contact porte la description du 23/11 ; « pilote karting
  Ain Caterham » et « Caterham Academy France pilote 2027 » → caterham.fr et caterhamcars.com, nous absents (attendu,
  aucun contenu à forcer). **Corrigé** : le nom de site affiché par Google est « GitHub » depuis septembre ; signal
  incohérent trouvé : le nœud WebSite déclarait le nom LONG en `name` alors que `og:site_name` dit « TPRacing » et que
  Google demande un nom court et cohérent → `name` « TPRacing », `alternateName` [« TPRacing - Thomas Papone Racing »,
  « Thomas Papone Racing »] ; `lastmod` de l'accueil au 30/11. Effet à relire à la prochaine passe SEO (Google met des
  semaines à reprendre un nom de site, et rien ne garantit qu'il le fasse sur un sous-domaine github.io). Aucun texte
  visible modifié, DA non touchée. **Questions à Thomas** : (a) demander l'indexation de pilote.html dans Search
  Console (bouton « Demander une indexation », titre et description du 23/11 jamais vus par Google) ? (b) sitemap
  bloqué depuis août : supprimer puis recréer l'entrée ? (question du 24/11, toujours ouverte). Prochain run : C ou A.
- 2026-11-29 (routine, AXE A : requalification du backlog, annoncée le 28/11 ; derniers axes B 28/11, C 27/11, B 26/11).
  T7 monté, À JOUR (8631edf). Mac en veille par intermittence pendant le run (horloge qui saute, `git pull` et captures
  figés) : relancé sous `caffeinate -i`. Mur des partenaires regardé à 1280 (filets complets, 0 débordement, 0 erreur
  console). **Requalifiés caducs** (la bande défilante et son bouton pause n'existent plus depuis la v3, aucune animation
  en boucle sur l'accueil) : popovers ancrés sur la bande (26/07 et sa reprise), rail de position sous la bande, ordre de
  tabulation du bouton pause ; « partenaires en situation » reformulé en complément du MUR. Backlog relu en entier : rien
  de disponible sans contenu ou accord de Thomas qui passe le test DA, donc **aucune modification du site** ce jour
  (pas de changement gratuit). SEO : rien modifié, RAS ; relecture Search Console du sitemap prévue le 30/11.
- 2026-11-28 (routine, AXE B : audit, dimension **QUALITÉ VISUELLE**, n°4, la plus ancienne de la rotation (03/11) ;
  derniers axes C 27/11, B 26/11, A 25/11 ; commit 7c04fb7). T7 monté, À JOUR. Backlog relu pour un axe A : tout ce qui
  reste est bloqué sur Thomas ou caduc (la bande partenaires défilante et son bouton pause n'existent plus depuis la v3 :
  items 556/608 et 1173 à requalifier sur le mur au prochain jour A), d'où un jour B. 22 fichiers image neufs scannés
  (bords, paires AVIF/WebP), 5 pages capturées écran par écran en 1280 et 390 en DPR 2 (75 vues, planches puis zooms),
  résolution effective mesurée sur chaque image. Images : propres. **Corrigés (typographie des petites largeurs)** :
  le menu du pied laissait un lien orphelin différent selon la page → tableau de 2 colonnes sous 600 px ; la ligne de
  fidélité coupait « présentes à / chaque saison » → coupure au slash seulement ; « Lapeyrouse, France » insécable.
  Vérifié 5 pages x 7 largeurs (320 à 1280) : rangées attendues, 0 erreur JS ; en prod : build `built`, marqueurs vus.
  SEO : aucun texte changé (insécable seulement), title, descriptions, JSON-LD et `lastmod` inchangés, RAS. Prochaine
  relecture Search Console du sitemap vers le 30/11.

- 2026-11-27 (routine, AXE C : veille, angle neuf **LE PREMIER ÉCRAN SUR TÉLÉPHONE** ; derniers axes B 26/11, A 25/11,
  B 24/11, C 23/11). T7 monté, `git pull` fait (2 commits rattrapés, T7 À JOUR). 8 sites regardés en 390 puis 1280
  (Leclerc, Piastri, Verstappen, Prema, Manthey, Tony Kart, Birel, Baltic), 3 vues chacun, bandeaux cookies refusés
  avant capture ; puis nos 5 pages en 390 x 844 et 390 x 667. Constat d'ensemble : nos premiers écrans tiennent la
  comparaison (un élément trop grand chacun, la section suivante qui entre sur l'accueil et le contact, la bande cinéma
  qui ferme le pilote). **Aucune modification du site** : rien ne passait le test des 4 questions sans contenu ou accord de
  Thomas (détail et motifs au backlog, « Idées de la veille 27/11 »). Item du 08/09 « la barre qui ne change jamais
  d'état » coché caduc : le `backdrop-filter: blur(9px)` de la nav a été retiré par la refonte v3 (6e67299).
  **Question à Thomas** : le 47 en matrice de points façon tour de chronométrage (vu chez Piastri), à un seul endroit ?
  SEO : rien modifié, RAS (vraie passe faite le 24/11, prochaine relecture Search Console du sitemap vers le 30/11).
- 2026-11-26 (routine, AXE B : audit, dimension **COHÉRENCE DE LA DA PAGE PAR PAGE**, n°3, pas refaite depuis le 24/10 ;
  derniers axes A 25/11, B 24/11, C 23/11 ; commit a2c517c). T7 absent, run sur un clone du scratchpad. Les 5 pages
  capturées écran par écran en 1280 et en 390 (98 vues), regardées en planches puis en zooms (boutons, puces réseaux,
  cartes de contact, pieds) contre DA-TPRACING.md. **Corrigés** : (1) la nav dit où l'on est sur pilote.html et
  contact.html (soulignement or de la page courante), jamais sur l'accueil, la page la plus longue : « L'association »
  et « Le projet Caterham » y pointent vers des sections, rien ne s'allumait. Elles se soulignent maintenant quand leur
  section passe au milieu de l'écran (même trait or, même règle CSS `.active`, rien de redessiné ; mouvement lié au
  geste du lecteur). Hors de ces deux sections (hero, presse, partenaires, clôture), rien n'est souligné. Les deux liens
  sont masqués sous 820 px, donc sans effet sur téléphone. (2) Le pied de mentions-legales.html écrivait « Mentions
  légales » en Inter dans la phrase, alors que les 4 autres pages posent un label Bebas Bold : même label, sans lien,
  `aria-current="page"`. Mesuré : police, corps, couleur et boîte identiques à contact.html au dixième de pixel en 1280
  et 390. 0 erreur console. **Regardé et propre** : biseaux des puces réseaux de pilote.html et des boutons de la 404 et
  de contact, brackets de la carte email, liseré des cartes de contact, frise du parcours (codes couleurs validés), pied
  des 5 pages (page courante retirée de la liste, cohérent). **Réfutés, à ne pas reprendre** : « TPRACING » en
  capitales dans la ligne légale de contact et dans les mentions = nom déclaré de l'association, pas une faute de marque.
  SEO : aucun titre, description, h1 ni JSON-LD modifié ; `aria-current` ajouté au libellé du pied ; lastmod inchangés
  (aucun mot changé).
- 2026-11-25 (routine, AXE A : finitions, vues en regardant les pages ; derniers axes B 24/11, C 23/11). T7 débranché en
  cours de run, fini sur un clone. **Accueil, « Le volant se transmet »** : la phrase des couleurs passait sur le casque de
  Patrice à 1280 (« L'or » recouvert). Elle tient en deux lignes égales (`text-wrap: balance`), entre les deux casques. Sous
  720 px de haut (portable 1366 x 768, barres déduites), le récit tombait sur les casques et les couleurs sur l'aplat vert,
  presque illisibles : titre borné à 7vh et récit calé dessous. Regardé de 901 à 1680 de large, 600 à 1050 de haut, plus
  390 et 320. **Pilote** : le lieu des chapitres héritait de l'interligne du texte courant (25 px pour 15 px de corps) et
  commençait une ligne par « / » à 390 : interligne 1,3, lignes équilibrées, « Château-Gaillard » insécable (interlettrage
  resserré sous 380 px, sinon il sortait de sa colonne à 320). **404** : surtitre « En attendant » retiré (zéro surtitre,
  redit par Thomas le 23/11). 0 erreur console, 0 débordement sur les pages touchées.
  Écarté : le surtitre « Sur Instagram » de pilote.html, dans la section de maj-feed-insta-site, pas touché.
  **Question à Thomas** : la 404 vouvoie (« La page que vous cherchez ») puis tutoie dans le jeu (« Teste tes réflexes »),
  alors que le reste du site vouvoie. Passer le jeu au vouvoiement ?
  SEO : aucun titre, description ni donnée structurée modifié, h1 et h2 inchangés, lastmod inchangés (mise en page).
- 2026-11-24 (routine, AXE B : audit, dimension **SEO, résultats Google réels + Search Console**, dernier relevé le 09/11 ;
  derniers axes C 23/11, A 22/11). T7 monté, à jour. **Vu dans Google** (Chrome connecté, donc résultats personnalisés,
  Dijon) : `contact.html` et `mentions-legales.html` sont INDEXÉES, un jour après la demande du 23/11 ; la description
  neuve de contact (Lapeyrouse, Ain) est déjà affichée, celle de l'accueil et le titre neuf du pilote pas encore.
  « tpracing » : 1er, avec des liens annexes pour la première fois (Contact, Mentions légales ; pas encore Le pilote,
  choix de Google). « thomas papone pilote » : pilote.html 1er, accueil 2e, puis Kartcom et Le Progrès. `site:` montre
  3 pages (accueil, contact, mentions), la page pilote n'y figure pas mais sort bien 1re sur sa requête. Hors du haut de
  la 1re page sur « pilote karting lyon association » (Actua, RLTeam, Team Kart R) et « caterham academy france 2027
  pilote » (Caterham, Facebook) : requêtes tenues par les acteurs en titre, rien à forcer. Nom de site affiché : toujours
  « GitHub » (côté Google). **Search Console** : sitemap toujours « Impossible de récupérer », envoyé le 23/11, jamais
  lu ; fichier servi sain (200, application/xml). Les performances n'ont pas pu être lues (connexion Chrome coupée).
  **Corrigé** : le zéro décoratif de « 05 rapports » (19/11) était un vrai caractère en `aria-hidden`, que les moteurs
  lisent : « 05 rapports ». Passé en `::before` avec texte de rechange vide ; le texte de la page dit « 5 », rendu regardé
  à 320, 375 et 1280, 0 erreur console. **Core Web Vitals** (prod, 390, mesure locale) : CLS 0 sur 4 pages ; LCP 0,36 à
  0,45 s, sauf accueil 3,0 s en première visite (la Caterham attend la fin de l'intro des 5 feux, aimée par Thomas :
  pas touché). **Écarté** : « Le parcours de Thomas » au lieu de « Voir le parcours » (ancre plus descriptive) : essayé,
  passe à la ligne à 375 et pousse la voiture de 40 px. SEO : fait (ci-dessus), lastmod inchangés, aucun texte visible
  modifié. DA non touchée.
  **Rappel groupé des questions ouvertes (dernier le 09/11)** : (a) NOUVELLE : un 3e article du Progrès existe, jamais
  cité sur le site, « Sport auto : Thomas Papone vise encore plus haut pour sa saison 2025 » (29/09/2024,
  https://www.leprogres.fr/sport/2024/09/29/sport-auto-thomas-papone-vise-encore-plus-haut-pour-sa-saison-2025 , ouvert
  dans Chrome). L'ajouter à la revue de presse ? Pas publié d'office : il annonce un objectif de finale au Volant F4
  qui n'est plus le cap du site. (b) Sitemap : supprimer puis recréer l'entrée dans Search Console, si toujours bloqué
  le 30/11 ? (c) Fiche Kartcom 2020 bien la tienne ? (d) Les 3 titres longs en mobile. (e) Kit presse. Prochain run : A ou C.

- 2026-11-23 (routine, AXE C : veille par captures, angle neuf **LE CALENDRIER**, plus une passe SEO demandée par Thomas
  le jour même ; derniers axes A 22/11, B 21/11). T7 monté, à jour. **Fait** : rangée des six circuits de l'accueil, nom du
  lieu en blanc cassé .88rem (il était gris .74rem, comme le numéro) ; défaut trouvé en mesurant : de 901 à 1199 px les six
  colonnes tombaient à 48 px, « Saintonge » dépassait de sa case → 3 colonnes dans cette plage. Mesuré de 320 à 1680 (10
  largeurs) : aucun nom hors case, 0 erreur console.
  **SEO** : titre de pilote.html « Thomas Papone - Pilote de sport automobile | TPRacing » ; descriptions accueil et contact
  ancrées dans l'Ain (le lieu n'apparaissait dans aucune) ; `max-image-preview:large` sur accueil, pilote et contact ;
  JSON-LD : Patrice ajouté aux fondateurs (seul Thomas y était, alors que la page dit « père et fils fondent TPRacing »),
  région, description de Thomas, `dateModified` du profil ; lastmod au 23/11. Non contrôlé ce jour : résultats Google réels
  et Search Console (WebSearch est géolocalisé US et ne voit pas le site ; dernier relevé le 09/11). **Consigne permanente
  ajoutée à la routine : ligne SEO à chaque run, vraie passe SEO chaque semaine.**
  **Search Console (fait à la demande de Thomas, même jour)** : sitemap.xml renvoyé (date passée au 23/11, état encore
  « Impossible de récupérer », jamais lu), indexation demandée et acceptée (file prioritaire) pour contact.html et
  mentions-legales.html, que Google ne connaissait pas du tout. À relire vers le 30/11. Si le sitemap reste bloqué :
  supprimer l'entrée puis la recréer (pas fait, demande l'accord de Thomas). Prochain run : B (Google réel + Search Console) ou A.

- 2026-11-22 (routine, AXE A : finition et complétude, page mentions-legales.html, la seule jamais reprise depuis la v3 ;
  les jours précédents : B le 21/11, A le 19/11, B le 18/11, C le 17/11 ; commit 2ee65d4). T7 monté, `git pull` fait (3
  commits rattrapés, T7 À JOUR). **Regardé** en 1280 et 375, écran par écran, puis texte relu contre le code. **Trouvé et
  corrigé** : (1) la date affichée « Dernière mise à jour / 17 juillet 2026 » (et le `dateModified` du JSON-LD) était
  périmée : le paragraphe Cookies a changé le 06/08 puis le 18/08 (retrait du jeu, « Une seule information ») sans que
  la date suive ; passée au 22 novembre 2026, date du changement de texte de ce jour, `lastmod` du sitemap aligné ; (2)
  « liens vers des plateformes externes (Instagram, LinkedIn, sites de presse) » oubliait TikTok, YouTube, Twitch,
  Facebook et les 14 sites partenaires : devient « des sites externes (réseaux sociaux, sites des partenaires, articles
  de presse) ». **Contrôlé et juste** : aucune ressource externe chargée sur les 5 pages (polices, images, vidéos servies
  par le site), seul `sessionStorage` `tp_intro` est écrit (index.html), ce que dit le paragraphe Cookies. **Écarté** :
  l'accordéon `details/summary` de la micro-liste du 26/07 (7 sections courtes, replier du texte légal gêne la lecture
  et Ctrl+F) ; un sommaire numéroté (la numérotation « 01 / » est interdite par la DA depuis le 09/08). Vérifié : 375 et
  1280, 0 erreur console. DA non touchée. Pas de question nouvelle. Prochain run : C ou B.

- 2026-11-21 (routine, AXE B : audit, dimension **RENDU À TOUTES LES LARGEURS, 320 à 1680**, n°2, pas auditée depuis
  le 24/09 ; les jours précédents : A le 19/11, B le 18/11, C le 17/11 ; commit 141ad94, EN LIGNE). T7 non monté : clone
  du scratchpad (le T7, à jour le 18/11, aura 3 commits de retard, `git pull` à son retour). **Méthode** : Playwright CDP,
  dépôt servi par `route`, cache désactivé, 5 pages x 11 largeurs (320, 360, 390, 414, 600, 768, 900, 1024, 1280, 1440,
  1680) après défilement complet ; par vue : éléments hors viewport non rognés par un parent, texte coupé, corps < 11,5 px,
  cibles tactiles < 24 px sous 768, ratio affiché des images hors `object-fit` ; puis captures ÉCRAN PAR ÉCRAN en
  défilant (accueil, pilote, contact à 320 et 1680, 404 et mentions à 320) regardées une à une. **Défaut trouvé et
  corrigé** : la photo 1988 de pilote.html (« Tout a commencé en 1987 ») était ÉTIRÉE en hauteur, ratio 1,686 au lieu de
  1,786 de 1024 à 1680 et 1,564 au lieu de 1,782 à 320 : sa légende verticale « 1988 / Formule Ford » (164 px avec le
  filet) est plus haute que la photo (155 px), la rangée de grille s'allongeait et l'image avec. Régression du 17/11.
  Correctif : `contain: inline-size` sur la légende (en `vertical-rl` l'axe inline est la hauteur, elle ne compte plus
  dans la rangée et prend la hauteur de la photo), filet minimal 24 → 12 px, écart 10 → 8 px, interlettrage .1em sous
  360 px. Après : ratios justes à toutes les largeurs (écart < 0,6 %), légende contenue dans la photo (vérifié en
  capture à 320 et 1280). **Propre** : 0 débordement horizontal sur les 55 combinaisons, 0 texte coupé, 0 corps trop
  petit, 0 erreur console. Faux positif : lien presse de 24 px à 600 (le `::after` de `.couvre` étend la cible à toute la
  ligne). Rappel de méthode : les captures pleine page vident les sections à `animation-timeline`, il faut défiler
  écran par écran. DA enrichie (règle durcie de la légende en lisière). Pas de question nouvelle. Prochain run : C ou A.

- 2026-11-19 (routine, AXE A : finition et complétude, deux items ouverts du backlog ; les jours précédents : B le 18/11,
  C le 17/11 ; commit dfa5539, EN LIGNE). T7 non monté : clone du scratchpad (le T7, à jour le 18/11, aura 2 commits de
  retard, `git pull` à son retour). **Fait** : (1) inventaire des liens externes à texte des 5 pages : 3 sans la flèche
  de sortie maison `.fl` (contact.html : « Page de l'association » sur bouton or, « @thomaspaponeracing » sur bouton
  marine ; accueil : « LinkedIn » de la clôture) → flèche ajoutée, avec `.btn-or .fl { stroke: currentColor }` pour
  qu'elle reste visible sur l'aplat or ; elle glisse de 3 px au survol comme les autres. (2) Bande de chiffres de la
  Caterham : « 5 » rapports devient « 05 », le zéro en blanc cassé à 32 % et `aria-hidden` (lecteur d'écran : « 5 »),
  aligné sur la numérotation 01-06 des circuits juste au-dessus. Vérifié en CDP (Playwright, route `tp.local`) à 1280,
  375 et 320, survol compris : 0 erreur console, aucun débordement hors le kart décoratif `k20` déjà connu, libellés
  sur une ligne. **Laissés sans flèche, avec motif** : icônes réseaux, titres presse (la ligne porte déjà « Lire »),
  liens dans le texte des mentions légales, puces réseaux du hero pilote. DA enrichie (entrée 19/11). Pas de question
  nouvelle. Prochain run : C ou B.

- 2026-11-18 (routine, AXE B : audit, dimension **LIENS INTERNES ET EXTERNES**, n°4, pas auditée depuis le 27/10 ; les
  jours précédents : B le 16/11, C le 17/11 ; commit e832cc1, EN LIGNE). T7 monté, `git pull` à jour. **Inventaire** :
  5 pages, 47 URL externes (dont 17 vers le site lui-même), 319 références internes (HTML, `srcset`, `url()` de
  styles.css, chemins de reflexes.js, icônes du webmanifest, liens de llms.txt, robots.txt et sitemap.xml). **Sain** :
  0 asset manquant, 0 ancre cassée, tous les `target="_blank"` portent `rel="noopener"`. Les 14 sites partenaires liés
  répondent 200 avec le `<title>` de l'entreprise (Hexagone Motors et SMD bien distincts) ; Midas 403 à curl mais ouvert
  dans le navigateur (115-117 rue Sully, inchangé) ; les 2 articles du Progrès 200 avec leur titre ; les 2 posts MyCitee
  de la revue de presse (8 et 9 octobre 2025) ouverts dans le navigateur, toujours en ligne ; LinkedIn = mur de
  connexion en anonyme (la page existe), Facebook 400 anti-robot connu ; YouTube, TikTok, Twitch, Instagram 200.
  Partenaires sans lien réexaminés : rien de neuf (détail dans la section du 24/08). **Corrigé** : (1) `sitemap.xml`
  datait l'accueil du 02/11 et pilote du 06/11, alors que le texte lu par Google a changé le 09/11 (fiche Academy) et
  le 17/11 (légendes 1987/1988) → 2026-11-09 et 2026-11-17 ; contact laissé au 05/10 (le 15/11 n'a changé que la mise en
  page). (2) `llms.txt` annonçait « les cinq circuits de la saison » alors que l'accueil en montre six (calendrier
  2027) → corrigé. Prod : build `built` sur e832cc1, sitemap et llms.txt de la prod portent les deux corrections.
  Aucun rendu touché, DA inchangée. Prochain run : A ou C.

- 2026-11-17 (routine, AXE C : veille, angle neuf **LA LÉGENDE PHOTO** ; les jours précédents : C le 12/11, B puis A le
  15/11, B le 16/11 ; commit e281600, EN LIGNE). T7 monté : `git pull` fait d'abord, il a rattrapé ses 12 commits de
  retard. 9 sites regardés (détail dans la section d'idées du 17/11). **Fait** : les deux photos de Patrice sur
  pilote.html prennent une légende verticale en lisière, « 1987 / Karting » et « 1988 / Formule Ford » (faits déjà dans
  l'alt et le texte, pas de contenu nouveau), Bebas Bold marine et filet or qui monte. Vérifié à 1280, 375 et 320 :
  0 erreur console, aucun débordement, image réduite de 300 à 277 px en desktop (la `sizes` reste couvrante).
  Fausse piste corrigée à la capture : la grille de la `figure` ciblait `picture`, qui est en `display: contents`,
  la légende tombait au-dessus de la photo. DA enrichie (vocabulaire + journal). Pas de question nouvelle. Prochain
  run : A ou B.

- 2026-11-16 (routine, AXE B : audit, dimension **CONSOLE ET JS**, pas auditée depuis le 08/10 ; les jours précédents :
  C le 12/11, B puis A le 15/11 ; commit d29177b, EN LIGNE). T7 non monté : clone du scratchpad (le T7 aura 12 commits
  de retard, `git pull` à son retour). **Méthode** : Playwright CDP, dépôt servi par `route`, 5 pages (dont une URL
  inconnue pour la 404) x 1280 et 375 x 4 scénarios : normal (intro, défilement complet), mouvement réduit, sans JS, et
  un scénario NEUF, **stockage bloqué** (`sessionStorage` et `localStorage` qui lèvent une SecurityError, comme en
  navigation privée stricte). Puis trois mesures neuves : requestAnimationFrame compté au repos, retour arrière
  (bfcache), trace CDP des repeints au repos. **Sain** : 0 exception, 0 erreur console hors la 404 attendue, aucun
  `.rvl` oublié, aucun texte resté invisible, sur les 40 cas ; sans JS tout s'affiche ; stockage bloqué = intro sautée
  proprement, rien de cassé ; 0 appel rAF en 3 s de repos sur les 5 pages ; retour arrière et avance servis par le
  bfcache (`pageshow` persisted = true). **2 défauts trouvés, CORRIGÉS** :
  1. **pilote.html repeignait la page 61 fois par seconde au repos** (183 images en 3 s, trace CDP) : le halo du point
     rouge « Saison 2027 » pulsait en `box-shadow`. Il devient un `::after` animé en `transform` + `opacity` : 0
     repeint, même dessin au pixel (5 instants de la boucle comparés à la prod, écart max 3/255), anneau fixe conservé
     en mouvement réduit.
  2. **Les entrées de page se jouaient pendant le pré-rendu** (le constat « Speculation Rules » laissé ouvert le
     12/09) : survoler un lien pré-rend la page cible, et l'entrée de la Caterham (accueil), les bandes cinéma
     (pilote) et les apparitions du haut de contact.html partaient hors écran. Elles attendent désormais
     `prerenderingchange`. **Le pré-rendu ne se mesure pas en CDP** : `PrerenderingDisabledByDevTools` sur toute session
     attachée (Playwright, et même websocket brut sans émulation ni script injecté, essayé sur la prod). Vérifié par un
     pré-rendu SIMULÉ (`document.prerendering` vrai puis événement à 3 s) : rien ne part avant, tout part après.
  **Constats du 12/09 relus** : la lightbox et les compteurs n'existent plus dans le code (items caducs, cochés) ; la
  fragilité d'ordre du bloc de script a disparu avec la v3 (accueil sans `navbar` ni `closest('.hero')` non gardé).
  Reste ouvert : le code recopié sur 5 fichiers (ligne de course, barre de nav), toujours sans divergence.
  Rappel groupé des questions ouvertes : fait le 09/11, pas de nouvelle question. Prochain run : A ou C.

- 2026-11-15, 2e run (routine du jour, AXE A : finition design ; le run de 00 h 35 était le B de la veille au soir, les
  précédents C le 12/11, A le 11/11 ; commit 27c9e51, EN LIGNE). T7 non monté : clone du scratchpad (le T7 aura 10
  commits de retard, `git pull` à son retour). Journée ouverte en REGARDANT les 5 pages à 1280 en CDP. Constat :
  contact.html alignait encore 3 cartes blanches identiques, l'interdit « cartes toutes identiques ». **Fait** : l'email
  passe en bandeau pleine largeur, son adresse devient l'élément trop grand de l'écran (Bebas 44 px à 1280, 27 px en
  téléphone, coupure avant l'arobase à 320), brackets d'angle or de la galerie ; LinkedIn et réseaux dessous. Vérifié à
  1680, 1280, 1024, 901, 900, 768, 390, 320 : 0 erreur console, aucun libellé rogné (`scrollWidth` contre
  `clientWidth`), seul débordement l'emblème décoratif déjà connu, boutons des deux petites cartes sur une ligne.
  Fausse piste : la grande case sur deux rangées (blanc plat). Pas de question nouvelle. Prochain run : C ou B.

- 2026-11-15 (routine, AXE B : audit **ACCESSIBILITÉ**, le précédent datait du 11/10 ; les jours précédents : C le 08/11,
  B le 09/11, A le 11/11, C le 12/11 ; commit 444e54a, EN LIGNE). T7 non monté : clone du scratchpad (le T7 aura 8 commits
  de retard, `git pull` à son retour). axe-core 4.10.2 sur 5 pages x 1280/390, contraste mesuré au pixel sur les 221
  nœuds ambigus, parcours Tab complet, puis une dimension NEUVE : le contraste forcé Windows. **Corrigé** : étapes
  inactives du rail de la frise 3,4 → 6:1 ; logo de l'en-tête et du pied selon le fond réel en contraste forcé (blanc
  sur sombre, couleur sur clair). Vérifié : les 3 modes capturés et regardés, 0 erreur console, 0 animation en mouvement
  réduit, débordements identiques (décors rognés connus). Faux positif écarté : « Le volant se transmet » lu par axe
  avant sa révélation. Reste : l'or sur clair (question du 15/07). Rappel groupé des questions ouvertes : fait le 09/11,
  pas de nouvelle question. Prochain run : A ou C.

- 2026-11-12 (routine, AXE C : veille par captures, angle neuf **LE TEXTE COURANT** ; les jours précédents : C le 08/11, B
  le 09/11, A le 11/11 ; commit 3a5bb76, EN LIGNE). T7 non monté : clone du scratchpad (le T7 aura 5 commits de retard,
  `git pull` à son retour). 13 sites ouverts, 6 regardés en 1280 et 390 avec leurs paragraphes mesurés (Leclerc, McLaren
  Heritage, Prodrive, Leica Welt, Rapha Journal, Singer), puis nos 5 pages mesurées de la même façon. **Constat central** :
  chez Leclerc le chapeau vaut 1,5 fois le texte courant et prend l'encre du titre ; notre `.lead` faisait 1,02 rem en
  gris, le texte courant à 2 % près. **Fait** : le chapeau devient un vrai palier, `clamp(1.1rem, .94rem + .5vw, 1.28rem)`
  (20,5 px à 1280, 17,6 px en téléphone), interligne 1,55, `text-wrap: balance`, couleur de la charte (marine sur clair,
  blanc cassé sur sombre) ; posé sur le hero de l'accueil (classe `lead` ajoutée), « Ils roulent avec nous », l'en-tête de
  contact et la 404. Vérifié en local à 1280x900, 1280x720 (boutons du hero visibles à 606 px), 390, 320 : 0 erreur
  console, débordements identiques à la prod (images du kart et SVG décoratifs rognés), lignes équilibrées regardées.
  Fausses pistes : 7 sites morts ou hors sujet (liste au backlog). Pas de question nouvelle à Thomas. Prochain run : B
  (accessibilité non auditée depuis le 11/10) ou A.

- 2026-11-11 (routine, AXE A : complétude technique, les deux restes « tailles d'image » de l'audit perf du 06/11 et le
  `-pl` simu resté ouvert depuis le 03/11 ; les 2 runs précédents étaient C puis B). T7 non monté : clone du scratchpad
  (le T7 aura 3 commits de retard, `git pull` à son retour).
  **Fait (commit 2ada1bc, EN LIGNE)** : sur pilote.html, (1) `pilote-simu-pl` 1360w servi de 481 à 700 px comme les
  autres `-pl` (ratio DPR 2 de 0,64-0,94 à 1,01-1,49), tiré du `-xl` par recadrage SIFT, sans original ; (2)
  `pilote-simu-l` 2000w entre le 1400 et le `-xl` 2800 (768-1024 DPR 2 et 1680 DPR 1 : 110 Ko au lieu de 139) ; (3)
  `frise-caterham-volant-m` et `frise-kart-gold-m` en 600w (27 + 29 Ko au lieu de 49 + 61 à DPR 1, qualité AVIF calée
  sur celle des 900 publiés, planche zoom x2 regardée). Re-mesure 13 largeurs x DPR 1 et 2 : plus aucun ratio < 1 à
  DPR 1, plus de sur-livraison x1,9. 0 erreur console, 0 débordement à 375, 560, 1280 ; captures regardées.
  **Corrigé dans le backlog** : l'audit du 06/11 lisait la BOÎTE (331/396 px) et non l'image recadrée en `cover` (354 à
  603 px) ; et le `sizes` 96vw de la simu n'était pas faux. **Écarté** : `-pl` de `frise-2015` (la source de 2015 n'a
  pas plus de pixels que le `-p` sur ce cadre) ; séparateurs SVG du marquee (ligne 463) SANS OBJET, la v3 ne pose plus
  de marquee. Pas de question nouvelle à Thomas (rappel groupé fait le 09/11).

- 2026-11-09 (routine, AXE B : audit, dimension **SEO TECHNIQUE + résultats Google réels**, pas refaite depuis le
  07/10 ; les 2 runs précédents étaient B puis C). T7 non monté : clone du scratchpad (le T7 aura 2 commits de retard,
  `git pull` à son retour).
  **Ce qu'on VOIT dans Google** (Chrome connecté, hl=fr) : `site:tpracing.github.io` = 2 résultats, et les deux défauts
  du 07/10 sont résorbés : l'extrait de l'accueil lit « Cap sur la Caterham » (plus « laCaterham ») et la fiche pilote
  porte le titre actuel. « Thomas Papone pilote » : pilote.html 1er, accueil 2e, devant Instagram, Le Progrès, Kartcom,
  LinkedIn, MyCitee. Le nom de site affiché reste « GitHub » (côté Google, rien à corriger dans le code).
  **Search Console** : 3 mois = 15 clics, 91 impressions, CTR 16,5 %, position moyenne 6,8 ; requêtes « tpracing »
  (7 clics / 12 impressions), « papone », « tp racing ». 2 pages indexées, 0 non indexée : contact.html et
  mentions-legales.html ne sont même pas DÉCOUVERTES, alors qu'elles sont liées depuis le menu et le pied des 5 pages.
  Le sitemap est TOUJOURS en « Impossible de récupérer », dernière lecture le 4 août (14 semaines), fichier servi sain
  (200, `application/xml`).
  **CORRIGÉ (commit 226e165, EN LIGNE)** : la sonde « texte collé » du 07/10, réécrite (elle doit compter les nœuds
  d'espace comme séparateurs, sinon tout le site sort en faux positif), trouve 3 collages sur l'accueil, nés avec la
  fiche technique Academy (commit 718e2a3, après l'audit du 07/10) : « Moteur170 chevaux », « Boîte5 rapports »,
  « Saison 202712 courses » (`</dt><dd>` sans espace). Un espace posé entre `</dt>` et `<dd>` ; géométrie de chaque
  élément de la fiche relevée avant/après à 320, 375, 390, 768, 1024, 1280, 1680 = identique. Sonde rejouée : 0
  collage sur les 5 pages, 0 erreur console.
  **Vérifié sain** : titles 27 à 65 caractères, descriptions 102 à 151, 1 h1 par page, aucun niveau sauté, canonicals
  justes, 404 en noindex, JSON-LD reparsés (6 blocs), 0 image sans alt (les 2 `<img>` de pilote.html sont dans un
  commentaire du feed), 0 id en double, 0 ancre morte, 0 fichier local manquant, `lang="fr"` partout. Sitemap : lastmod
  de l'accueil (02/11) et du pilote (06/11) = derniers changements de CONTENU ; les commits plus récents (03, 06, 08/11
  sur l'accueil, 24/10 sur contact, 27/10 sur les mentions) sont de la mise en forme ou un lien technique, laissés
  tels quels (même doctrine que le 07/10).
  **Écarté, avec motif** : ajouter la fiche Kartcom (`kartcom.com/pilot/papone-thomas/`, un seul résultat : Ligue
  Rhône-Alpes, Lavilledieu, 08/03/2020, P14 en finale Nationale) au `sameAs` du nœud Person : identité très probable
  mais non confirmée, et un `sameAs` affirme que c'est la même personne. Question à Thomas ci-dessous.
  **Rappel groupé des questions ouvertes (1 fois par semaine)** : (a) **Search Console, à faire par Thomas** (action
  sur le compte, hors mandat de la routine) : Sitemaps > supprimer puis renvoyer `sitemap.xml` (bloqué depuis le 4
  août), puis Inspection de l'URL > Demander l'indexation pour `contact.html` et `mentions-legales.html` (jamais
  découvertes). (b) La fiche Kartcom 2020 (Lavilledieu, P14) est-elle bien la tienne ? Si oui, elle rejoint le
  `sameAs`. (c) Sporteed.fr présente TPRacing en « Moto cross » (fiche annuaire de Lapeyrouse) : à corriger sur leur
  site par l'association si tu le souhaites. (d) Les 3 titres à reformuler soumis le 08/11 (« Envie d'écrire la suite
  avec nous ? », « Tout a commencé en 1987 », « La suite s'écrit maintenant » trop longs en mobile). (e) Kit presse
  téléchargeable (02/11). Prochain run : A ou C.

- 2026-11-08 (routine, AXE C : veille par captures, angle neuf **L'INTERTITRE**, comment une section s'annonce ; les jours
  précédents : A puis B le 06/11, A puis B le 03/11, dernière veille le 02/11 ; commit d0552da, EN LIGNE). T7 monté, `git pull`
  à jour. 9 sites ouverts, 7 regardés en 1280 et 390 (McLaren, Ferrari, VCARB, Toyota Gazoo Racing, M-Sport, Rapha, Kart
  Republic), puis nos 9 titres de section capturés un par un. **Constat central** : la moitié des écuries s'annoncent par
  une étiquette de rubrique numérotée ou slashée (M-Sport « 01 / », TGR « / NEWS »). C'est le surtitre-rubrique déjà rejeté
  par Thomas le 09/08, la veille le confirme comme signature de gabarit, ÉCARTÉ. **Fait** : M-Sport en 390 laisse ses
  capitales étendues sortir de l'écran, ce qui m'a fait mesurer nos titres sur 6 largeurs : à 320 px « Ils parlent de nous » et
  « Ils roulent avec nous » passaient sur 3 lignes (plancher fixe 1,6 rem). Corrigé par le plancher calé sur la largeur du
  02/11, vérifié en local de 320 à 1680 (2 lignes jusqu'à 430, tailles inchangées au-dessus de 390, console vide) puis en
  prod. **Question pour Thomas** (backlog, veille 08/11) : 3 titres que seule une reformulation ramène à 2 lignes sur
  téléphone, dont « Envie d'écrire la suite avec nous ? » à 4 lignes à 375. Fausses pistes : Porsche Motorsport (consentement
  hors DOM, on n'accepte pas), Ducati (403), Aimé Leon Dore (page blanche). Prochain run : A ou B.
- 2026-11-06 bis (routine, 2e passage du jour, AXE B : audit, dimension **PERF / POIDS RÉELS**, pas auditée depuis le 16/09 ; les
  jours précédents : A plus tôt ce jour, A puis B le 03/11 ; commit 2952f3b, EN LIGNE). T7 monté. **Méthode neuve : mesure sur la PROD**,
  Chrome CDP + Playwright, LCP, CLS et longues tâches par PerformanceObserver, octets réels par `Network.loadingFinished` (remplace la
  modélisation du 16/09, Resource Timing restant inutilisable) ; téléphone 390 DPR 3 en 4G lente (1,6 Mb/s, 150 ms, CPU x4), 1280 DPR 1,
  1680 DPR 2, 5 pages. **Défaut n°1, invisible à l'œil depuis la v3 : CLS de la page pilote 0,105 sur téléphone (au-dessus du seuil 0,1),
  0,065 à 0,068 sur ordinateur.** Les bandes cinéma du hero s'ouvraient en `height` : l'arête haute de la bande basse montait, un
  décalage compté à chaque image. Passées en `transform: scaleY` : **CLS 0,000 aux 3 formats en prod**, même ouverture à l'œil. Mon
  1er essai à `50 / 11` laissait un fil de la photo entre les deux bandes fermées (un transform n'est pas calé sur le pixel), vu sur
  capture, d'où `51 / 11` ; couture contrôlée fermée à 1280, 375 (écart de couleur limité au grain de 6-7 sur 255).
  **Défaut n°2 : les préchargements de l'intro partaient 500 ms trop tard en 4G lente.** Le script suivait la feuille de style, or un
  script attend la CSS qui le précède. Déplacé avant : l'emblème est prêt à 1 980 ms au lieu de 2 870 ms, les préchargements partent à 1 208 ms au lieu de 1 795 ms.
  **Défaut n°3 : `sizes` faux au hero de l'accueil**, pilote affiché 171 px à 1280 et déclaré 22vw (282 px) : ratio 3,3, 39 Ko au lieu de 15. Sizes
  réécrits sur 16 largeurs mesurées (l'image suit la hauteur du montage plafonné à 840 px : pilote `min(17vw, 281px)`, voiture `min(49.5vw, 830px)`,
  karts `min(65vh, 604px)` et `min(69vh, 641px)`). **Tailles `-ml` ajoutées** (voiture 1200w 60 Ko au lieu de 97, 1987 1100w 28 au lieu de 47, 2024 1150w
  49 au lieu de 84) : c'est le trou entre `-m` et plein pour un téléphone DPR 3 et un écran 1920 DPR 1. Comparaison à 100 % avec l'actuel regardée : pas d'écart visible.
  **`embleme-masque.png` (47 Ko) → WebP sans perte, 19 Ko**, alpha identique au pixel (différence 0), PNG retiré du dépôt (il reste dans l'historique git).
  **Résultat en prod** (une mesure par configuration, donc ordre de grandeur) : accueil téléphone, 1er écran 404 → 339 Ko, LCP 3 392 → 3 020 ms ; sans intro 337 → 273 Ko ; scroll
  complet 819 → 703 Ko ; 1280 DPR 1 438 → 386 Ko. **Vérifié avant push** : 5 pages jusqu'à 7 formats, 0 erreur console, 0 débordement, CLS 0, fichier servi lu pour chaque image.
  **Réfutés** : `embleme-3d.webp` demandé 3 fois = artefact du cache désactivé, 0 Ko en cache normal ; LCP accueil 2,5-2,7 s sur ordinateur = la durée de
  l'intro 5 feux, voulue et AIMÉE, sans intro 1,1 à 1,3 s dont environ 1 s de connexion à froid : **ne pas y toucher** ; vidéos différées, 0 octet au chargement. **Sain** : aucune requête externe, TBT
  faible. **Vu une seule fois, non creusé** : longue tâche de 359 ms sur mentions-legales au téléphone (CPU x4), pas de script lourd sur cette page, à revérifier au prochain audit.
  **Piège de capture** : `page.screenshot` de Playwright rétablit le viewport du contexte et ignore `Emulation.setDeviceMetricsOverride` ; capturer par `Page.captureScreenshot`. Le LCP de la page pilote reste le H1 et non la photo plein cadre (image à faible détail ignorée par Chrome), sans conséquence.
  Prochain run : C ou A (veille depuis le 02/11).
- 2026-11-06 (routine, AXE A : finition, l'item annoncé le 03/11 ; les jours précédents : A puis B le 03/11, B et C le 02/11 ;
  commit 3e2e647, EN LIGNE). T7 monté, `git pull` à jour. **Fait** : 3e taille `-xl` pour le hero et les 5 photos de la frise de
  pilote.html, servie seulement quand l'écran en a besoin. **Mesure** : à 1680 en DPR 2, on passe de 0,49 (simu), 0,52 (2015),
  0,61 (karting), 0,71 (hero, FEED), 0,74 (Caterham) à 0,84 ou plus partout (hero 0,95, simu et FEED 0,99, Caterham 1,02, karting et
  2015 0,84) ; à 1280 et 1440 en DPR 2, tout est au-dessus de 1. **Deux recettes** : LUT 3D du 03/11 pour hero, FEED, karting
  et Caterham (`fabrique_xl.py`) ; **transfert de détail** pour simu et 2015 (`fabrique_detail.py`, tous deux dans
  `Communication/Etalonnage site/`) : le fichier publié agrandi garde exactement ses couleurs, seul le détail fin de luminance
  vient de l'original, recalé SIFT puis ECC, et pour le simu seulement à l'intérieur du sujet, donc le fond bleu nuit reste uni
  et il n'y a aucun halo (l'impasse du 03/11 est levée). **`sizes` corrigés** : ils décrivaient la boîte, pas l'image recadrée
  en `cover`. Une photo paysage dans une boîte haute demande environ 1,5 fois la hauteur de la carte, laquelle suit `100vh - 180px`.
  Hero `max(100vw, 150vh)`, karting `max(48vw, 150vh - 270px)`, Caterham `max(44vw, 123vh - 220px)`, FEED et 2015 corrigés
  aussi de 701 à 900 px (tablette portrait : FEED 0,73 → 1,02, 2015 0,49 → 0,80, hero 0,78 → 1,04). **Poids** : +343 Ko
  d'AVIF pour un écran Retina à partir de 1440 qui parcourt toute la page (+85 Ko seulement au-dessus de la ligne de flottaison),
  sous le plafond de 500 Ko ; rien pour les téléphones ; DPR 1 inchangé jusqu'à 1280, sauf le karting (+78 Ko, 0,86 → 1,72 à 1280 x 800). Exception mesurée : 1920 en DPR 1 prend
  simu et 2015 en `-xl` (besoin 1 646 px pour des fichiers de 1 400 et 1 600), soit environ +130 Ko, accepté. AVIF q48 pour karting,
  Caterham et 2015 après comparaison à 100 % avec q56 : pas de différence visible, 30 % de moins. **Vérifié** : 9 combinaisons
  largeur x DPR (390 à 1920) par Chrome CDP, fichier choisi et résolution réelle lus par `new Image()`, 0 débordement, 0 erreur
  console, captures du rendu regardées, crops à 100 % avant/après regardés sur les 6 photos. **Fausses pistes** : LUT sur 2015
  (blancs brûlés, bruit de téléphone rendu dur, rejetée à l'œil) ; `sizes` fixe `1080px` pour le karting (faux : la carte suit la
  hauteur de l'écran). **Noté** : le visage de `pilote-simu` publié reste aplati par l'étalonnage d'origine, le détail ne le rattrape
  pas ; les -pl restent absents pour simu et 2015 de 481 à 700 px (0,75), le transfert de détail peut les fabriquer un prochain A.
  Rappel groupé des questions à Thomas : kit presse (02/11), « avec nous » en or sur 2 titres (24/10), logos en une encre (05/10). Prochain run : C ou B.

- 2026-11-03 bis (routine, 2e passage du jour, AXE B : audit, dimension **QUALITÉ VISUELLE / BORDS D'IMAGES**, la plus
  ancienne de la rotation, pas refaite depuis le 30/09 ; le passage du matin était un A, le 02/11 un C puis un B ; commit
  8b2511e, EN LIGNE). T7 monté, `git pull` à jour. Détail dans « Constats de l'audit QUALITÉ VISUELLE n°3 » du backlog.
  **Corrigé** : les 6 tracés Academy de l'accueil finissaient de se dessiner à `cover 55%`, donc seulement une fois la
  rangée passée dans la moitié haute de l'écran ; rangée centrée, chaque boucle restait ouverte de 5 à 10 % (mesuré par
  `stroke-dashoffset`, vu sur capture), ce qui défaisait le travail du 25/10 (« une boucle fermée chacun »). Plage passée à
  `entry 10% cover 35%`, la même que le mur des partenaires : boucles fermées dès que la rangée atteint 60 % de la hauteur
  d'écran, en 1280 comme en 390. Mouvement réduit inchangé (animation coupée, tracé plein). **Vérifié** : mesures avant/après
  à 5 positions de scroll x 2 largeurs, capture regardée, 0 erreur console ; build et prod contrôlés en fin de run.
  **RAS ailleurs** : 40 paires AVIF/WebP cohérentes (même taille, écart moyen < 1/255 par canal), 0 image cassée sur
  5 pages x 2 largeurs, bords et détourages regardés zoomés. Fausses pistes listées au backlog. Prochain run : A ou C.

- 2026-11-03 (routine, AXE A : finition, l'item du backlog laissé ouvert le 02/11 faute de T7 ; les jours
  précédents : C puis B le 02/11 ; commit 794011c, EN LIGNE). Sur demande de Thomas en cours de run, la
  routine elle-même a été remise à jour (pièges du T7 et des fichiers locaux à ne pas committer, push par
  `gh auth git-credential`, recette de vérification Chrome CDP + Playwright puisque `preview_start` est
  refusé en run planifié, mots géants en réserve, intro aux 5 feux AIMÉE, traces de pneus REJETÉES pour
  l'intro). **Fait** : les 6 originaux de la page pilote retrouvés sur le T7 par appariement SIFT (1 129
  photos, dont celui du simulateur, noté introuvable depuis le 22/09) ; versions `-pl` pour le hero,
  Caterham, FEED et karting, même cadre que le `-p` (localisé dans l'original, rotation < 0,01°), même
  étalonnage (LUT 3D apprise de l'original vers le `-p` publié, écart 1,5 à 2,8/255), AVIF q56
  (indiscernable de q62 à 100 %, 17 % plus léger). Servies de 481 à 700 px : 0,93 à 1,49 de la
  résolution utile au lieu de 0,53 à 0,94. Poids : +276 Ko d'AVIF pour un écran de cette plage qui
  parcourt toute la page, rien pour les autres. `lastmod` de la page pilote au 03/11. **Vérifié** :
  mesures DPR 1, 2 et 3 de 390 à 768 (téléphones et DPR 1 toujours sur le `-p`), 0 erreur console,
  0 débordement, captures à 600 et 700 regardées dont un crop à 100 % ; build `built`, marqueur et
  fichier `-pl` servis en prod. **Fausses pistes** : `frise-2015` (photo de téléphone, cadre plafonné
  à 980 px) ; `pilote-simu` (détourage publié, LUT puis guided filter rejetés sur capture, voir backlog).
  **Prochain** : la 3e taille Retina des photos de la frise (originaux et mesures notés au backlog).

- 2026-11-02 bis (routine, 2e passage du jour, AXE B : audit, dimension **RENDU À TOUTES LES LARGEURS, 320 à
  1680**, pas refaite depuis le 24/09, la plus ancienne de la rotation ; le passage de 05h10 était un C ; commit
  63dee37, EN LIGNE). T7 monté au début puis déconnecté en cours de route : travail poursuivi sur un clone du
  scratchpad (les fichiers non suivis du T7, `_cadre.html` et deux images, n'ont pas été touchés). 5 pages x 11
  largeurs mesurées, captures regardées, détail dans « Constats de l'audit RENDU n°2 » du backlog. **Corrigé** :
  titre « Le volant se transmet » ramené à 16 px des bords dès 320 ; 6 icônes du pied sur une ligne sous 360 px
  (5 pages). **À faire depuis les originaux du T7** : 2e taille des photos portrait `-p` pour 600 à 700 px.
  **Vérifié** : 55 vues sans débordement, titre rogné, erreur console ni échec réseau ; build `built`, les deux
  marqueurs en prod. **Pièges** : le lancement Playwright de Chrome se fige (3 min puis échec) ; lancer Chrome
  soi-même en `--headless --remote-debugging-port` et `connect_over_cdp` ; ne PAS fermer de contexte (`close`
  bloque ~8 min), un seul contexte et `set_viewport_size` par page ; servir les fichiers par `ctx.route` sans
  serveur ; `naturalWidth` d'une image en `srcset` w est corrigé de la densité (mesurer via `new Image()`) ;
  geler les animations (`animation-play-state: paused`) vide les sections à `animation-timeline`, ne pas le
  faire pour regarder. Prochain run : A ou C.

- 2026-11-02 (routine, AXE C : veille par captures, angle neuf **LA REVUE DE PRESSE** ; les jours précédents : B le 27/10,
  aucun run du 28/10 au 01/11, dernière veille le 20/10 ; commit a8ce96f, EN LIGNE). T7 monté, `git pull` à jour (sitemap
  du feed). 8 sites regardés en 1280 et 390, 4 autres morts ou vides (liste au backlog). **Fait** : la revue de presse de
  l'accueil date toutes ses lignes (MyCitee : 8 octobre 2025, lu sur la page du post) et passe en ordre antichronologique
  comme toutes les listes vues ; dates en `<time datetime>` ; `lastmod` de l'accueil au 02/11. **Vérifié** : section
  capturée avant/après en 1280, 390 et 320 (harnais `page.route` sur le dépôt), 0 erreur console, 0 élément hors cadre.
  **Constat** : notre liste a déjà la structure de la meilleure référence (mory-sacko.com/presse) et elle s'empile mieux
  qu'elle sur téléphone. **DA** : la ligne « mots géants outline derrière les sections (Héritage, En piste, 47, Presse) »
  décrivait la v2, ils ne sont plus posés depuis la v3 ; DA-TPRACING.md corrigé. **Question ouverte** : kit presse
  téléchargeable (voir backlog). **Piège outillage** : macOS n'a pas `timeout`, un `timeout 300 cmd | grep` échoue en
  silence et fait croire à une capture bloquée.

- 2026-10-27 (routine, AXE B : audit LIENS, n°3 après le 24/08 et le 29/09 ; les jours précédents : B le 24/10, A le
  25/10, rien le 26/10 ; commit cf7ec8b, EN LIGNE). T7 non monté : clone dans le scratchpad. **Inventaire** des 5 pages :
  47 URL externes (dont 17 vers le site lui-même dans le JSON-LD et les og:image), 141 références internes, ancres
  `#...` croisées entre pages. **Résultat** : 0 asset manquant (HTML, styles.css, reflexes.js, site.webmanifest), 0
  ancre cassée, tous les `target="_blank"` portent `rel="noopener"`. Les 13 sites partenaires liés répondent 200 et leur
  `<title>` est bien celui de l'entreprise (aucun domaine parqué ni racheté) ; les 3 pages légères (MBE 3,5 Ko, F3C
  4 Ko, Combe 7 Ko) ont été lues : vrais sites WordPress ou maison avec leur JSON-LD. Midas répond toujours 403 à curl
  mais s'ouvre dans le navigateur (titre « Midas LYON TETE D'OR », rue Sully). Les 2 articles du Progrès répondent
  200 avec leur titre. LinkedIn 999 et Facebook 400 = filtres anti-robot connus ; le profil Facebook n'a pas pu être
  rejugé en visiteur anonyme (le navigateur de la routine y est connecté), décision du 30/09 inchangée. Partenaires
  sans lien réexaminés : GPI toujours « Site non publié » Webador, aucun domaine pour Les Frang'Ain, AMS Rénov et DMPI.
  **Corrigé** : (1) `sitemap.xml` datait l'accueil du 07/10 alors que son contenu a changé les 19, 20 et 25/10
  (Academy 2027, fiche technique, tracés) → `lastmod` 2026-10-25 ; pilote, contact et mentions laissés à leur date,
  leurs changements depuis étant visuels ou d'accessibilité, pas de contenu. (2) Le lien de confidentialité GitHub des
  mentions légales passait par une redirection → URL finale `/en/`. Le `?cbrd=1` de YouTube est une redirection de
  consentement cookies propre à curl, laissé. Les 5 posts Instagram relèvent de la routine du feed, non touchés.
  Prod : build `built` sur cf7ec8b, sitemap et mentions de la prod portent les deux corrections. **Piège outillage** :
  `git push` depuis le clone a semblé figé (invite du trousseau) ; le push était en fait passé, `git -c
  credential.helper='!gh auth git-credential'` avec `GIT_TERMINAL_PROMPT=0` évite l'attente.

- 2026-10-25 (routine, AXE A : complétude design, item du backlog ; les jours précédents : C le 20/10, B le 24/10 ;
  commit 21a1fbc, EN LIGNE). T7 monté, `git pull` à jour. **Fait** : les tracés de la Caterham Academy sur l'accueil.
  Alès superposait 8 chemins (piste de vitesse, raccourcis et morceaux du circuit rallye asphalte) et Lédenon 3 (piste 1,
  piste club et une liaison) : rendus, ce sont deux pelotes au milieu de quatre silhouettes nettes. Requête Overpass
  `highway=raceway` sur chaque site : Alès a une voie fermée « Circuit d'Alès » de 2 498 m (officiel 2 500), Lédenon une
  voie fermée de 3 138 m (officiel 3 150) ; ce sont elles seules qui sont dessinées désormais. **Magny-Cours n'était pas
  concerné** : sa voie fermée de 4 441 m (officiel 4 411) était déjà la seule tracée, l'item du backlog le comptait à
  tort ; ma projection régénère son tracé au dixième près (écart de 0,1 unité en x), ce qui a servi de contrôle.
  **Au passage** : Dijon commençait par un aller-retour sur la ligne droite (retracée en fin de boucle) et Val de Vienne
  par un éperon de même nature ; retirés, chaque `path` est désormais une boucle simple qui revient à son point de
  départ. **Vérifié** : rendu isolé des 6 avant/après, puis page réelle (Playwright + `page.route` sur le dépôt) en
  1280, 375 et 1280 en mouvement réduit : 1 chemin par circuit, `stroke-dashoffset` à 0 une fois le bloc passé, 0 erreur
  console, éléments hors cadre identiques au relevé du 20/10 (1 à 1280, 2 à 375, décoratifs connus). La plaque or vue
  au-dessus de Dijon sur la capture 375 était le lien d'évitement révélé par la touche Tab du harnais, pas un défaut.
  Prod : build `built` sur 21a1fbc, index.html de la prod identique au dépôt (shasum). **Piège outillage** : overpass-api.de
  et ses miroirs ont répondu 502/504 pendant plusieurs minutes pour Alès ; un `bbox` explicite au lieu d'`around` est
  passé au retour du serveur. Le Python système n'a pas les certificats (urllib en échec SSL) : passer par curl.

- 2026-10-24 (routine, AXE B : audit, dimension **COHÉRENCE DE LA DA PAGE PAR PAGE**, pas refaite depuis le 11/08, donc
  jamais depuis la refonte v3 ; les jours précédents : A les 18 et 19/10, C le 20/10, aucun run les 21 à 23/10 ; commit
  300cc29, EN LIGNE). T7 monté, `git pull` à jour. Les 5 pages capturées fenêtre par fenêtre en 1280 et en 390 (35 +
  39 vues, Playwright + `page.route` sur le dépôt), puis REGARDÉES en planches et en pleine résolution contre DA-TPRACING.md.
  **Corrigés** : (1) le bandeau de fin de contact.html (« Envie d'écrire la suite avec nous ? ») était le **seul aplat
  marine du site à quatre angles droits**, une plaque de gabarit posée sous trois cartes et entre des boutons biseautés.
  Il prend le biseau du portique de la 404 (16 px, coins haut-droit et bas-gauche), donc la règle déjà en place, rien de
  redessiné. (2) La ligne légale du pied, sur les 5 pages : Inter à gauche, lien Bebas à droite, la moitié droite tombait
  **4 à 5 px plus bas** (mesuré : tops 5742 contre 5747 à 1680), le padding de cible tactile du lien poussant la boîte.
  `align-items: baseline` sur `.foot-bas` : dernières lignes de base identiques au dixième de pixel à 1280 et 1680, rien
  ne change en dessous de 900 (les deux moitiés y passent l'une sous l'autre). **Vérifié** : 5 pages x 6 largeurs (320 à
  1680), avant contre après, 0 erreur console, éléments hors cadre identiques ; captures du bandeau en 1280 et 390 et zoom
  de la ligne légale regardés. Prod : build `built` sur 300cc29, 200, marqueurs présents dans styles.css et contact.html.
  **Écart de documentation corrigé** : DA-TPRACING.md disait le vert visible « seulement dans la bande origines ». Faux
  depuis la v3 : il signe l'HÉRITAGE, de façon cohérente sur les deux pages (classe `.v` : « se transmet » et la bande
  verte du diptyque sur l'accueil, « en 1987 » sur pilote.html). Règle réécrite telle qu'elle se joue.
  **Réfutés, à ne pas « corriger » un autre jour** : (a) le TP or de la signature au-dessus du logo blanc dans le pied
  mobile, tranché le 04/09 (écart porté au pas du pied, constant en proportion, aucune largeur seuil) ; (b) le bouton or
  du hero de l'accueil à côté du bouton or de la nav, contraire à la règle (2) du 22/09 « un seul aplat or par écran »,
  mais cette règle a été écrite pour le hero du diptyque et le hero Caterham de la v3 a été validé tel quel par Thomas
  sur prototype : la règle est annotée dans la DA, le hero n'est pas touché ; (c) les cartes de la frise du parcours
  en aplats or, blanc et rouge, contraires en apparence à « l'or n'est jamais une surface » : c'est le code couleur
  de la frise v3 validée, et ce sont des plaques posées sur des photos, pas des cartes blanches à barre d'accent.
  **QUESTION THOMAS (nouvelle)** : deux titres d'affilée de l'accueil finissent sur le même mot en or, « Ils roulent
  AVEC NOUS » puis « Envie d'écrire la suite AVEC NOUS ? », à moins d'un écran d'écart en 1280. L'écho est-il voulu, ou
  préfères-tu que l'un des deux change (par exemple « Ils roulent avec nous » garde son or et la clôture passe l'accent
  sur « la suite ») ? Rien publié sans ton accord. **Piège outillage** : sur ce site le `scroll-behavior: smooth` fait
  qu'un `window.scrollTo` suivi d'une capture photographie une position intermédiaire (vues en double) ; forcer
  `scrollBehavior='auto'` et `behavior:'instant'`. Un premier chargement à 1680 a compté 24 éléments hors cadre contre 2,
  deux reprises donnent 2 : refaire la mesure avant d'y croire. `collage-origines.webp` toujours modifié et non
  commité, laissé tel quel.

- 2026-10-20 (routine, AXE C : veille par captures, angle neuf **LE CHIFFRE** ; les jours précédents : A les 18 et
  19/10, la veille n'avait pas tourné depuis le 09/10 ; commit 718e2a3). T7 monté, `git pull` à jour. 9 sites
  REGARDÉS en desktop 1280 et mobile 390 (liste, observations et mécanismes au backlog, section « Idées de la veille
  20/10 ») ; 5 sites morts ajoutés à la liste. **Fait** : la bande 170 / 5 / 12 du bloc Academy devient une fiche
  technique, `<dl>` à trois niveaux (libellé or Bebas « Moteur / Boîte / Saison 2027 » précédé d'un mini-damier de
  12 px à cases de 3 px entières, chiffre, précision), filets verticaux entre colonnes ; sous 600 px, lignes de
  chronométrage (libellé et précision à gauche, chiffre à droite, filet entre les lignes). Textes inchangés au fond
  (« en 2027 » passe dans le libellé). **Vérifié** : 1680, 1280, 768, 601, 600, 375, 320, 0 erreur console, rien ne
  déborde du bloc, éléments hors cadre identiques au 19/10 (1 ou 2 décoratifs connus), zoom du mini-damier regardé
  (cases de 2,25 px au premier essai, floues en DPR 1, recalées à 3 px). **Écartés** : compte à rebours (Haas) et
  bloc « Prochaine course » (Sainz), car ils présenteraient la Caterham comme acquise et un calendrier provisoire
  comme ferme. **Piège outillage** : le `http.server` lancé depuis le T7 a perdu son dossier courant en cours de run
  (cwd introuvable, toutes les ressources en 404 sauf la page) ; le relancer suffit, à soupçonner dès qu'une page
  locale perd ses styles. `collage-origines.webp` toujours modifié et non commité, laissé tel quel.

- 2026-10-19 (routine, AXE A : complétude, correction factuelle ; les jours précédents : C le 09/10, A le 10/10, B le 11/10,
  A le 18/10 ; donc 2e jour A d'affilée, le maximum : le prochain run doit être C, la veille n'a pas tourné depuis 10 jours ;
  commit d224262, EN LIGNE). T7 monté, `git pull` à jour. **Constat** en relisant l'accueil avant de choisir l'axe : le bloc
  Caterham Academy annonçait encore le format **2026** (5 tracés Pau-Arnos, Alès, Nogaro, Magny-Cours, Lédenon et
  « 12 courses sur ces 5 circuits en 2026 »), alors que la saison visée est 2027 et que le dossier sponsoring a été
  corrigé le 16/10 sur la source primaire (article Caterham Cars France du 18/09/2026, rouvert le 16/10 : « 12 courses
  sur 6 circuits », calendrier provisoire Alès, Dijon, Val de Vienne, Haute Saintonge, Magny-Cours, Lédenon). Le site
  était la dernière pièce restée sur l'ancien format. **Fait** : (1) les 3 tracés nouveaux tirés d'OpenStreetMap
  (Overpass, `highway=raceway` hors karting, stands et motocross), la boucle retenue étant le cycle le plus long du
  graphe des voies, contrôlé par sa longueur : Dijon 3 727 m, Val de Vienne 3 780 m, Haute Saintonge 2 228 m, proches
  des longueurs officielles ; nord en haut, simplification Douglas-Peucker 0,1 unité ; Alès, Magny-Cours et Lédenon
  repris à l'identique (mêmes chemins, recentrés). (2) Le SVG unique devient une liste ordonnée de 6 SVG : à 375 px
  l'ancien SVG de 560 unités rendait les noms à environ 7 px, ils font maintenant 11,8 px partout, et la rangée passe
  à 3 colonnes sous 600 px. (3) Chaque tracé porte son numéro de meeting (01 à 06, or, Bebas Bold) : l'ordre du
  calendrier est une information, les dates ne sont pas écrites car provisoires. (4) Le chiffre devient « 12 courses
  sur ces 6 circuits en 2027, calendrier provisoire » (phrase de la source, aucune donnée inventée). **Défaut trouvé au
  passage et corrigé** : en mouvement réduit, l'animation était coupée mais le pointillé restait décalé (`stroke-dashoffset: 1`),
  donc les tracés étaient INVISIBLES pour ces visiteurs depuis la v3 ; capture d'avant à l'appui. **Vérifié** : 1280,
  375, 320, 768, 1680, avec et sans mouvement réduit, 0 erreur console ; éléments hors cadre identiques avant et après
  (1 ou 2 décoratifs déjà connus) ; zooms des tracés regardés. Prod : build `built` sur d224262, 200, marqueurs présents.
  **Écartés** : redessiner Alès, Magny-Cours et Lédenon (ils montrent plusieurs variantes de piste superposées, à
  reprendre un jour avec la même méthode du cycle le plus long, noté au backlog) ; afficher les dates (provisoires).
  **RAPPEL GROUPÉ DES QUESTIONS OUVERTES (le précédent datait du 07/10)** : (a) Search Console, à faire par Thomas :
  renvoyer `sitemap.xml`, demander l'indexation de `pilote.html`, `contact.html` et de l'accueil. (b) Logos partenaires
  en une seule encre (05/10 bis). (c) Les 3 photos sans original retrouvé (22/09). (d) Une phrase personnelle pour ouvrir
  2015 dans le parcours (09/10). (e) Contraste de l'or sur fond clair, qui couvre aussi 2 titres et la 404 (15/07, 11/10).
  (f) NOUVEAU : si le calendrier Academy 2027 change (il est provisoire), le bloc de l'accueil est à mettre à jour avec
  la même recette ; le dire à la routine suffit. `collage-origines.webp` toujours modifié et non commité, laissé tel quel.
- 2026-10-18 (routine, AXE A : finition design ; les jours précédents : C le 09/10, A le 10/10, B le 11/10, puis pause
  demandée par Thomas du 12 au 18/10, levée par lui-même le 16/10 ; le run du 17/10 a échoué à la limite d'usage, aucun
  commit entre le 11 et aujourd'hui ; commit 4f8e37c, EN LIGNE). T7 monté, `git pull` à jour. Item du backlog pris : le
  filet or de `.diag-haut`, signalé le 10/10 « à regarder un jour de design avec un avant/après ». **Mesuré** (Playwright,
  dépôt servi par `page.route`, DPR 2, épaisseur dorée intégrée par colonne à 10, 50 et 90 % de la largeur) : le filet de
  3 px, centré sur la coupe, ne montrait que **1,0 à 1,9 px** selon la page et la largeur (pilote.html à 1680 : 1,0 px,
  presque un cheveu), donc deux clôtures « identiques » qui ne l'étaient pas. **Premier essai** (filet posé juste sous la
  coupe, `top: 1.15vw`) : 2,4 à 2,9 px, mais le zoom x5 montre un **liseré gris** au-dessus de l'or, l'anticrénelage du
  `clip-path` laissant voir le marine. **Retenu** : 4 px dont 1 enfoui sous la coupe (`top: calc(1.15vw - 1px)`), le bord
  anticrénelé tombe dans l'or ; et `left/right: -6px`, car le zoom des extrémités a montré une **encoche marine** à chaque
  bout (rectangle pleine largeur tourné de 1,3 deg), présente aussi en prod avant. Résultat : 2,4 à 3,3 px visibles sur
  les deux pages, bords propres. **Innocuité** : 5 pages x 6 largeurs (320 à 1680), ancienne règle contre nouvelle :
  `scrollWidth`, nombre d'éléments hors cadre et erreurs console identiques (0 erreur). Prod : build `built` sur 4f8e37c,
  200, shasum de styles.css identique dépôt/prod, épaisseur remesurée en ligne = valeurs locales. Pas de rappel groupé
  des questions ouvertes cette fois (dernier le 07/10, la pause a gelé la semaine) : à faire au prochain run.
  `collage-origines.webp` toujours modifié et non commité sur le SSD, laissé tel quel.
- 2026-10-11 (routine, AXE B : audit ACCESSIBILITÉ, le précédent datait du 06/09, avant la refonte v3, l'intro
  « départ » et ses traînées ; les jours précédents : C le 09/10, A le 10/10 ; commit d832a90, EN LIGNE). T7 monté,
  `git pull` à jour, aucun run frère du jour. Harnais Playwright + `page.route` (dépôt servi sans serveur), axe-core
  4.10 (cdnjs) en WCAG 2.2 AA + best-practice après défilement complet, parcours clavier Tab par Tab (anneau,
  élément couvert via `elementFromPoint`, opacité), animations actives sous reduced-motion, feuille 1.4.12 injectée
  à 1280, 390 et 320. **Corrigé** : 3 contrastes (labels de la frise à opacité .8, or foncé de la fidélité 4,41,
  mot « vert » 4,2), le focus caché sous le voile de l'intro (une touche le retire), le bouton de nav et
  « THOMAS » qui sortaient de l'écran à 320 px avec l'espacement agrandi. **Innocuité prouvée** par la géométrie de
  tous les liens de nav, titres et boutons, local contre prod, 5 pages x 8 largeurs (320 à 1680) : seul écart = le
  h1 du pilote sous 375 px, voulu (il débordait sa colonne de 9 px à 320 px en prod). Prod : build `built` sur
  d832a90, 200, marqueurs présents sur les 3 fichiers. **Reste** (backlog) : l'or sur fond clair dans 2 titres et
  sur la 404, la question du 15/07 couvre donc aussi les titres ; `target="_blank"` non annoncé (06/09). Rappel
  groupé non refait (le dernier date du 07/10). `collage-origines.webp` toujours modifié et non commité sur le
  SSD, laissé tel quel.
- 2026-10-10 (routine, AXE A : finition design ; les jours précédents : A le 06/10, B les 07 et 08/10, C le 09/10 ;
  commit 53242c0, EN LIGNE ; relancé par « Try again » après un premier passage interrompu avant toute modif). T7 monté,
  `git pull` à jour, aucun run frère du jour. Accueil et pilote recapturés fenêtre par fenêtre en 1280 et l'accueil en
  390 (Playwright, dépôt servi par `page.route` ; la capture pleine page est inutilisable ici : le récit « Le volant se
  transmet » est piloté par le défilement et reste vide, le mur partenaires aussi). **Constat qui ne se voyait qu'en
  comparant les deux fins de page** : la clôture de pilote.html entre par la diagonale + filet or (règle v3 n°1, « une
  frontière se dit par la diagonale et un filet or »), celle de l'accueil par un raccord droit blanc/nuit. **Fait** :
  `#contact` prend la classe `.diag-haut` de styles.css (aucune recette nouvelle), padding haut compensé de la pente
  (110 px + 2.3vw, 90 px + 2.3vw sous 760). Revue de presse : `text-wrap: balance` sur `.revue .titre` (le titre MyCitee
  laissait « parties » seul en ligne 2 à 1280) ; premier essai raté et rattrapé à la capture : l'équilibrage coupait
  avant « » », les 6 guillemets passent en `&nbsp;` (balayage du texte visible des 5 pages : plus aucun guillemet
  sécable). **Vérifié** à 320, 375, 768, 1024, 1280, 1680 : filet or présent (`::before` or calculé), titre à la même
  distance de l'arête qu'avant, 0 élément hors cadre, 0 erreur console ; zooms x2 de l'arête. Prod : build `built` sur
  53242c0, 200, marqueurs présents. **Constat laissé** (backlog) : le filet de `.diag-haut` n'est visible que sur
  ~1,5 px de ses 3, sur les deux pages. **Écartés** : poser le filet sur TOUTES les diagonales de l'accueil (5 arêtes,
  le filet redeviendrait un gabarit, leçon du 09/08) ; redessiner la revue de presse (pas de coupures papier sur le T7,
  les visuels du Progrès ne sont pas à nous).
- 2026-10-09 bis (routine, AXE C : veille par captures, angle neuf **LE PARCOURS**, les deux runs routine précédents
  étaient des audits B ; commit ce91110, EN LIGNE) : 5 sites de pilotes regardés en 1280 et 390 (Leclerc, Hadjar,
  Norris, Gasly, Russell ; Piastri /about en 404), plus notre frise recapturée dans les mêmes conditions. Constat qui
  ne se voyait qu'en mettant les captures côte à côte : chez Leclerc les vides du chapitre portent une trame
  (quadrillage incliné), chez nous les 5 cartes collantes de la frise et l'en-tête « Le parcours » étaient du marine
  plat, seul endroit sombre du site sans les pointillés carbone. Corrigé avec NOTRE recette existante (26 px,
  alpha .035), aucune variante. Vérifié en local 1280 et 375 (0 erreur console, 0 débordement, trame visible au zoom
  dans les marges de la carte) puis en prod. Sonde étendue aux 5 pages (grands fonds sombres sans trame) : seuls
  `#academy` et `#presse` de l'accueil en sortent, ils portent le grain `.grain::after` de la v3, RAS. Une question pour Thomas (phrase personnelle pour ouvrir 2015),
  une idée notée non retenue (photo nette parmi photos éteintes), 4 écartées avec motif, détail au backlog.
  Outillage : les sites à défilement JS (Lenis et consorts : `scrollHeight` = hauteur de fenêtre) ne se capturent
  pas par `scrollTo`, il faut de vrais crans de molette (`page.mouse.wheel`), 6 x 250 px entre deux vues.
- 2026-10-09 (HORS ROUTINE, idée de Thomas sur l'intro du 08/10, commit 7e29d93, EN LIGNE) : « j'aime le
  drapeau à damier qui s'anime, mais mets des traînées qui passent de la gauche du T jusqu'à passer le
  damier pour se diluer dans le virage du P ». Fait : géométrie de l'emblème relevée au pixel (face de la
  barre de y 18 à 115, damier x 406 à 522, bord extérieur du bol du P à x 760 vers y 140) ; trois couloirs
  à y 46, 70 et 94 (le central en or chaud, les deux autres blancs) partent dans le vide à gauche du T,
  filent en ligne droite dans la barre, franchissent le damier puis suivent le bol du P en se resserrant
  et s'y éteignent. Tête et queue effilée = 4 tirets superposés aux têtes alignées (`pathLength` 1000)
  plus un halo flou, en SVG dans le repère de l'emblème, 0 octet d'image en plus. Minutage : départ à
  0,56 / 0,61 / 0,66 s (l'emblème a fini de glisser), 0,62 s de course, les têtes passent le damier vers
  0,93 s et les feux (décalés de 0,1 s) s'allument juste derrière elles dès 0,95 s, extinction à 1,7 s,
  pose sur le menu à 1,75 s inchangée. Vérifs : aperçu vidéo puis intro réelle capturée en direct en 1280
  et 390, 0 erreur console ; prod : build `built`, marqueur présent.

- 2026-10-08 bis (routine, AXE B : audit, dimension **CONSOLE ET JS**, pas auditée depuis le 12/09, donc jamais
  sur la v3 ni sur l'intro « départ » livrée le jour même ; les 3 jours précédents : A, B, puis la session de
  Thomas). T7 monté, `git pull` à jour, aucun run frère (le run du 07/10 était la session de l'intro).
  **Méthode** : Playwright sur le Chrome installé, dépôt servi depuis le disque par `page.route`, 5 pages
  (dont une URL inconnue pour la 404) x 1280 et 375 x 4 scénarios : normal (intro, défilement complet, jeu
  des feux de la 404), mouvement réduit, sans JS, réseau lent (images de l'intro retardées de 0,4 et 2 s,
  état de l'intro relevé toutes les 200 ms). Relevés : erreurs et avertissements console, exceptions,
  requêtes en échec ou en 4xx, `.rvl` jamais révélés après défilement, textes longs restés à opacité 0.
  **3 défauts trouvés, CORRIGÉS (commit 8730a33, EN LIGNE)** :
  1. **« Sur Instagram » (kicker de pilote.html) ne s'affichait JAMAIS**, en 1280 comme en 375. Il porte
     lui-même `.rvl` et la règle des kickers le rogne en `clip-path: inset(0 100% 0 0)` : surface visible
     nulle, ratio d'intersection 0, le seuil .15 n'est jamais atteint (même piège que la trace du 06/10).
     À 1 px de départ le ratio ne vaut que 0,0009, insuffisant. Correctif dans styles.css seulement (la
     section du feed n'est pas touchée) : `.kicker.rvl` balaie par un **masque** dégradé net glissé de
     100 % à 0 (même geste, même durée, même retard), qui ne compte pas dans l'intersection (ratio 1
     mesuré) ; repli sans JS et mouvement réduit mis à jour. `.rvl .kicker` (observé par son parent) garde
     son clip-path. Vérifié par capture 1280 et état révélé en 375.
  2. **L'intro n'attendait pas vraiment l'emblème.** `decode()` de `embleme-3d.webp` refuse au hasard
     (« The source image cannot be decoded », 2 chargements sur 3 dans un essai, l'image arrive pourtant
     intacte) : course entre `loading="lazy"` et le masque CSS du même fichier (sans le masque ou sans le
     lazy : 3/3 OK). Le `.catch(() => {})` transformait ce refus en feu vert, donc l'attente ajoutée le
     matin même sautait une fois sur deux. Un refus renvoie maintenant à l'état réel de l'image
     (`complete` + `naturalWidth`, sinon attente de `load`/`error`). Le lazy est gardé : il évite de
     télécharger l'emblème aux visites sans intro.
  3. **Sur connexion lente, l'intro jouait à vide** : images à 2 s, le repli de 700 ms lançait la
     chorégraphie sur un voile marine vide pendant environ 1,3 s, l'emblème surgissant en cours de route.
     À 700 ms sans emblème prêt (ou image en échec), l'intro est désormais **abandonnée** : le voile se
     lève en 0,4 s, les reveals et l'entrée du hero partent. Relevé après correctif : images à 0 et 0,4 s =
     intro jouée complète ; à 2 s = voile levé à 0,7 s, aucun temps à vide. Chorégraphie recapturée en
     temps réel (0,35 / 1 / 1,55 / 2,1 / 3 s) en 1280 et 390 : identique à la version validée.
  **Vérifié sain** : 0 exception et 0 erreur console sur les 5 pages dans les 4 scénarios (seule la
  réponse 404 attendue de l'URL inconnue) ; le jeu des feux de la 404 répond (faux départ détecté) ;
  mouvement réduit = intro jamais jouée, rien de bloqué ; sans JS = `#intro` masqué, tout le contenu
  visible (le récit de l'histoire reste à 0 en haut de page, c'est une animation pilotée par le
  défilement en CSS, pas un défaut JS). Prod : build `built` sur 8730a33, 200, marqueurs présents,
  intro jouée et kicker révélé sur la prod réelle sans erreur. Piège outillage : `git push` depuis le
  T7 a répondu « cannot lock ref » alors que le push était passé (le dépôt distant était déjà sur le
  commit) : vérifier `git fetch` + `pages/builds` avant de repousser.
  **Écarté** : passer `loading="lazy"` en chargement normal sur l'emblème de l'intro (corrige aussi la
  course) car il serait alors téléchargé à chaque visite, intro ou pas.

- 2026-10-08 (HORS ROUTINE, demandes directes de Thomas, commit d435ec6, EN LIGNE) : **nouvelle intro
  « départ » et clôtures à 3 traits.** Point de départ : les traces de pneus du 30/09 « font trace de
  tracteur », il veut « plus fin, plus sympa, du style des animations F1 ». Étape 1, deux directions en
  aperçu vidéo (A trajectoires courbes, B lignes de vitesse inclinées) : Thomas choisit B. Étape 2, « pense
  à la suite Adobe » : traînées refaites dans Photoshop (`halo.jsx` : flou directionnel 140 px décalé de
  sa moitié pour que rien ne dépasse devant la tête, halo en mode Écran 5 et 16 px, éclat anamorphique
  étiré à 1100 %, point chaud, grain), converties en transparence par l'opération inverse du mode Écran
  (alpha = canal max, couleur divisée par alpha) ; composition posée dans Illustrator (`compose.jsx`) et
  relue depuis le .ai (`lire.jsx`), assemblée en SVG de 25 Ko. Étape 3, Thomas : « trop Star Wars, il y
  en a trop, joue plus avec le logo, suis les codes de montage, fais une grande analyse ». Analyse faite
  en REGARDANT les génériques officiels F1 2026, logo F1 2018, WEC, Formula E et F1 Academy (images
  extraites par Playwright, détail et codes dans DA-TPRACING.md du 08/10). Prototype validé sur vidéo
  puis intégré : l'emblème arrive filé et surexposé avec sa traînée or, freine, ses 5 rangées de damier
  s'allument comme les feux F1 et s'éteignent d'un coup, il se pose sur le logo du menu (même timing
  qu'avant : pose à 1,75 s, voile levé à 2,25 s). **L'intro ne démarre qu'une fois l'emblème et sa
  version filée décodés** (classe `.go`, 700 ms au plus), sinon elle pouvait jouer à vide sur une
  connexion lente. Poids : 4 fichiers préchargés seulement quand l'intro joue (filé 21 + 15 Ko, traînée
  8 Ko, feux 2 Ko : une seule image, les 5 rangées isolées par clipPath) contre 81 Ko pour l'ancien SVG
  des traces. Clôtures : `lignes-fin.svg` (21 Ko, 3 traits) ; sur mobile, la bande ne grossit plus
  (scale 1.7 retiré), l'image s'élargit à 160 % vers la droite avec une fenêtre verticale à 30 % pour que
  la 47 en or entre dans la bande (avant, le masque ne laissait voir que le quart bas, où il n'y avait que
  du blanc). Vérifs : intro capturée en temps réel en 1280 et 390, 0 erreur console, fins de page
  1280 et 390 sur accueil et pilote (bande sous les boutons en mobile : 604 > 594 et 494 > 476), les
  2 seuls débordements mesurés sont les karts du hero, identiques avant la modification. Prod : build
  `built` (resté 12 min en deploy côté GitHub sans incident déclaré, il a fini seul), les 5 fichiers
  en 200, `intro-traces.svg` en 404, marqueurs présents sur les 2 pages. Sources Adobe, planches de
  veille et aperçus archivés dans `Communication/Refonte design site/Intro depart (08-10)/` sur le T7.

- 2026-10-07 (routine, AXE B : audit, dimension **SEO TECHNIQUE + résultats Google réels**, le dernier passage
  datait du 23/09 au matin, soit AVANT la refonte v3 du même jour : la v3 n'avait jamais été auditée sous cet
  angle ; les 3 runs précédents étaient A, B, C). T7 monté, `git pull` à jour, aucun run frère actif.
  **Ce qu'on VOIT dans Google** (Chrome connecté, `site:tpracing.github.io`, hl=fr) : 2 résultats. L'extrait de
  l'accueil commence par **« Cap sur laCaterham »** : le h1 de la v3 est fait de deux `<span>` en `display:block`
  sans espace entre eux, l'écran les montre sur deux lignes mais le texte extrait les colle. La fiche pilote
  affiche toujours le titre au tiret cadratin retiré le 18/07 (page pas réexplorée depuis près de 3 mois). Le
  nom de site affiché est « GitHub » et non TPRacing, alors que le nœud WebSite (name + alternateName) est juste
  sur l'accueil : rien à corriger côté code, Google ne l'a pas encore repris. **Search Console** (compte connecté
  au Chrome) : 29 clics au total, 2 pages indexées, 0 non indexée, Core Web Vitals sans données (trafic trop
  faible) ; le sitemap est TOUJOURS en « Impossible de récupérer », dernière lecture le 4 août (9 semaines),
  fichier servi pourtant sain (200, `application/xml`, XML valide).
  **CORRIGÉ (commit 56c9b03)** :
  1. **Texte collé, le défaut et tous ses frères.** Sonde neuve (Playwright) : pour chaque paire de nœuds voisins
     dont l'un au moins n'est pas `inline`, signaler une lettre ou un chiffre collé à une lettre ou un chiffre.
     **42 collages** : accueil 22 (h1, h2 « Le volantse transmet » et « La CaterhamAcademy », légendes
     « 1987Patrice » / « 2026Thomas », chiffres « 170chevaux », « 5rapports », « 12courses », revue de presse
     « Le Progrès23 avril 2024 », « Partie 1Partie 2 », les 3 arguments partenaires, les 2 boutons du hero) ;
     pilote.html 20 (le rail de la frise « 2026 Caterham2026 Simu », les 5 étapes « 2026Pôle Mécanique d'Alès /
     16 juilletTest Caterham Academy... », la ligne « Caterham AcademyPilote47 ») plus le h1 « Thomas<br>Papone »
     qui donne « ThomasPapone » en textContent. Remède : UN espace dans le source à chaque frontière (et après le
     `<br>`). Un espace entre deux blocs ou deux éléments flex ne crée aucune boîte, mais je ne l'ai pas supposé :
     **géométrie de chaque élément (x, y, largeur, hauteur) relevée avant/après sur 6 largeurs (320 à 1680) x 2
     pages = 0 écart sur 207 + 247 éléments**, référence relevée deux fois pour s'assurer qu'elle était
     déterministe (les captures pixel ne le sont pas : bande partenaires et grain bougent). Sonde rejouée : 0
     collage sur les 5 pages ; h1 de toutes les pages relus en textContent ; 0 erreur console en 1280 et 375 ;
     heros recapturés en 1280 et 390, inchangés. contact, mentions et 404 étaient déjà propres.
  2. **lastmod du sitemap** : les 4 dates étaient au 23/09 alors que l'accueil et pilote.html ont changé les 05,
     06 et 07/10 et contact.html le 05/10. Remis aux dates de dernier changement de CONTENU (accueil et pilote
     07/10, contact 05/10, mentions 23/09 : le commit du 05/10 sur cette page n'a touché que le poids du logo,
     ce n'est pas un changement de contenu et un lastmod qui bouge pour rien perd la confiance de Google).
  **Vérifié sain** : 5 pages en 200, une URL inconnue rend la 404 en 404 ; 1 h1 par page, aucun niveau de titre
  sauté ; titles 27 à 65 caractères, descriptions 128 à 151 ; canonicals justes ; og:site_name sur les 5 pages ;
  3 cartes OG en 1200x630 ; JSON-LD reparsés sans erreur ; llms.txt cohérent avec la v3 (Gold Kart 47, frise,
  presse) ; robots.txt inchangé.
  **Report du 23/09 tranché, écarté avec motif** : le nœud WebSite `#site` référencé sans être redéfini sur les
  pages secondaires. Google ne lit le WebSite (nom de site) que sur l'accueil, et une référence `@id` vers un
  nœud d'une autre page est du linked data valide ; le recopier 3 fois ajouterait du texte à maintenir sans
  rien changer à l'affichage.
  **Rappel groupé des questions ouvertes (1 fois par semaine)** : (a) **Search Console, toujours à faire par
  Thomas ou en session avec lui** : Sitemaps > supprimer puis renvoyer `sitemap.xml` (bloqué depuis le 4 août),
  puis Inspection de l'URL > Demander l'indexation pour `pilote.html` (titre périmé dans Google), `contact.html`
  et la page d'accueil (pour que l'extrait « laCaterham » soit relu). C'est une action sur le compte, hors
  mandat de la routine. (b) Logos partenaires en une seule encre (05/10 bis). (c) Les 3 photos sans original
  retrouvé (22/09).

- 2026-10-06 (routine, AXE A : finition design, le dernier jour A datait du 28/09 ; les 3 runs précédents étaient
  C, C, B). T7 monté, `git pull` à jour, aucun run frère actif (`list_task_runs` : seul ce run en cours). Les 5 pages
  capturées en 1280 défilé (Playwright + `page.route` sur le dépôt) pour choisir le chantier en REGARDANT. Constat :
  les deux sections qui FERMENT les pages sont les deux dernières plaques plates du site. Accueil `#contact` : titre
  et coordonnées à gauche, moitié droite marine nue (et à 1680 la ligne de contact basculait seule à droite, sans
  rien autour) ; pilote `.cta-final` : titre, phrase et bouton CENTRÉS sur l'aplat, le « layout symétrique sage »
  de la liste des signaux à bannir. **Fait (commit ce44101, EN LIGNE)** : les deux titres parlent d'« écrire la
  suite », donc les deux sections reçoivent la même écriture, les traces de pneus Caterham de l'intro du 30/09
  (`assets/img/intro-traces.svg`, réemployé tel quel, aucun octet neuf sur l'accueil quand l'intro a joué, 36 Ko
  gzip sur pilote.html, chargé en lazy). Classe partagée `.traces-fin` dans styles.css : moitié droite (64 %),
  entrée en fondu côté texte par `mask-image`, balayage `clip-path` dans le sens de la course au premier passage à
  l'écran (coupé en `prefers-reduced-motion`, masqué à l'impression) ; sous 900 px, bande de 240 px sous le texte,
  grossie x1,7 depuis le bas (sinon l'image entière tient dans 390 px et les traces deviennent des fils), débord
  latéral rogné par `section:has(> .traces-fin) { overflow-x: clip }`. Texte à gauche partout : pilote `.cta-final`
  aligné à gauche (h2 640 px, phrase 520 px), accueil `#contact` empilé en colonne à toutes les largeurs.
  **Vérifs** : 2 pages x 6 largeurs (1680, 1280, 1024, 900, 390, 320) + mouvement réduit, captures relues (pas de
  trace sous un texte, sous un bouton ni sous « LinkedIn ») ; 5 pages x 2 largeurs : 0 erreur console, 0 requête
  404, scrollWidth == innerWidth ; prod : build `built`, empreintes identiques dépôt/prod sur index, pilote et
  styles.css, captures en ligne à 1280 et 390. **Trois pièges trouvés en route, à retenir** : (1) un `clip-path:
  inset(0 100% 0 0)` de départ rend l'image « invisible » pour Chrome : `loading="lazy"` ne la charge JAMAIS et
  l'IntersectionObserver ne la signale jamais (constaté : image non chargée à toutes les largeurs, chargée en
  mouvement réduit) ; correctif : départ à `calc(100% - 1px)` ET observer la SECTION parente, pas l'image (un seuil
  de 15 % sur 1 px visible n'est jamais atteint) ; (2) à 1680 le `flex-wrap` + `space-between` de `#contact`
  posait la ligne de contact sur les traces or : on ne voit ça qu'à la plus grande largeur ; (3) sur téléphone, le
  masque se lit AVANT le grossissement, il faut donc compter le haut de l'image agrandie dans la zone transparente
  (40 % transparent, opaque à 75 %), sinon les traces remontent derrière le bouton. Fausses pistes écartées : une
  photo du kart de Valence 2022 en panneau effilé (le site doit parler de la voiture et pas du kart, retour du
  23/09, et les clichés montrent tous le dossard 324) ; un 47 géant en contour (la DA v3 préfère la vraie plaque 47
  au 47 géant) ; reprendre le montage du hero (emblème + détourage) en pied de page, ce serait le hero deux fois.

- 2026-10-05 ter (routine relancée « Try again » après les deux runs C du jour ; AXE B, dimension **PERF ET POIDS
  RÉELS**, pas auditée depuis le 16/09, donc avant la refonte v3, l'intro aux traces et la photo de contact).
  Méthode neuve, plus simple que la réimplémentation Python du 16/09 : Playwright (channel chrome) avec
  `page.route` qui sert le dépôt depuis le disque et COMPTE les octets de chaque fichier réellement demandé par le
  navigateur, page chargée puis défilée jusqu'en bas (lazy compris), 1280 DPR2 et 390 DPR3. Poids brut (HTML et CSS
  non compressés) : accueil 655 Ko avant défilement, 851 Ko tout défilé ; pilote 446 puis 1115 Ko en desktop (dont
  206 Ko de vignettes Insta, gérées par `maj-feed-insta-site`) ; contact 235 Ko ; mentions et 404 environ 193 Ko.
  En prod (gzip) : accueil 21,5 Ko, pilote 12,5 Ko, CSS 13,5 Ko, intro-traces.svg 36,6 Ko. 0 fichier manquant, 0
  erreur console, aucune vidéo (le dossier n'existe plus depuis la v3). **1 défaut trouvé et corrigé** (commit
  d83d8ec) : le logo couleur de la nav était le fichier de 585x503 (26,9 Ko) pour 58x50 affichés, 5 fois trop
  grand, sur les 5 pages et dans le chemin critique (la refonte v3 avait annulé le recalibrage du 08/08). Nouveau
  `logo-couleur-degrade-nav.png` 150x129 (9,9 Ko), calé sur le cas le plus exigeant mesuré (42 px de haut en
  téléphone DPR3 = 126 px), redimensionné en alpha prémultiplié. Le fichier d'origine reste intact (logo du JSON-LD
  et logo central du mur partenaires, 220 px affichés). Fausse piste écartée : la version quantifiée à 256 couleurs
  (2,9 Ko) crée des paliers visibles dans le fondu or vers marine du P, gardée en RGBA pleine. Contrôles sains :
  toutes les images à `srcset` choisissent la bonne variante, le masque de l'emblème (1400 px pour 769 px affichés
  au maximum) est à la bonne taille. Orphelins : `logo-secondaire-blanc.png` et `logo-secondaire-couleur.png` (31
  Ko, jamais référencés, aucun coût pour le visiteur), laissés en place. Vérifs : 5 pages x 4 largeurs (320, 390,
  1280, 1680), logo net à la capture, largeur affichée inchangée (58,1 px), scrollX bloqué à 0 partout.

- 2026-10-05 bis (relance du run du 02/10, bloqué par la limite d'usage hebdomadaire, exécutée en parallèle du run
  du jour ; AXE C, angle **LE PARTENAIRE**, comment une écurie ou un athlète financé montre ses sponsors). Sites
  REGARDÉS en 1280 et 390 (CDP) : sainteloc.com (accueil + /partenaires/), manthey-racing.com, team-malizia.com,
  teamvismaleaseabike.com/partners/, art-grandprix.com, projet-devenir.com. Écartés : forwardracingteam.com (bloque le
  harnais), racing.porsche.com (fenêtre cookies inaccessible au script), irondames.ch (aucun partenaire montré).
  **Défaut trouvé chez nous en confrontant** : à 1280 (DPR 1 et 2), le filet entre les colonnes 5 et 6 du mur
  partenaires disparaissait (deux logos semblaient partager une case). Cause mesurée : les cases animées au défilement
  passent sur leur propre calque et le fond blanc de l'une recouvrait le filet de sa voisine (filet présent en
  reduced-motion). Correctif : le blanc passe sur `.mur`, les cases n'ont plus de fond ; filets internes remesurés
  présents à 1024, 1100, 1180, 1280, 1366. Constats de veille, à instruire (rien publié) : (1) ART, Saintéloc et
  Visma ramènent tous les logos à UNE couleur (gris ou blanc), nos 18 logos gardent leurs couleurs d'origine, choix
  validé sur le prototype v3 : QUESTION THOMAS, garder ou essayer une maquette monochrome marine ? (2) Manthey et
  Saintéloc montrent les partenaires SUR la voiture en photo serrée (stickers sales, en situation) plutôt qu'en mur,
  ce que confirme l'en-tête photo posé ce matin sur contact.html. (3) QUESTION THOMAS : existe-t-il une vraie photo de
  partenaires venus sur un circuit avec TPRacing ? Saintéloc ouvre sa page partenaires sur ce que vit l'invité, nos
  trois arguments sont du texte seul. Détail des idées et des sites écartés au backlog, section « veille 05/10 bis ».

- 2026-10-05 (routine, AXE C : veille par captures, angle neuf **LA PAGE CONTACT**, puis implémentation le jour
  même). Cadence : B le 29/09 et le 30/09, C pas faite depuis le 27/09, nouvelle semaine. T7 monté, `git pull` avant
  modif (déjà à jour). 6 sites REGARDÉS (liste et sites morts au backlog, section « Idées de la veille 05/10 ») en
  1280 et en 390. **Constat de départ, vu sur notre propre capture avant toute veille** : contact.html = un bandeau
  marine nu + trois cartes blanches identiques, aucune photo ; chez 4 des 5 sites de course regardés, la page contact
  s'ouvre sur une photo de piste qui survit en téléphone. **Fait** (commit 7265e8b) : (1) montage de marque
  `contact-tete` depuis CLV_2190 (Valence 2022, la photo de la carte OG contact, le kart couvert des stickers
  partenaires), duotone marine avec hautes lumières dorées, voile marine 10 %, vignette ; script archivé
  `/Volumes/ TPT7/TPRacing/contact_tete_build.py`, sources PNG dans `Communication/Refonte design site/contact-tete
  (05-10)/`. Deux variantes jugées côte à côte : la marine pure était froide et plate, retenue celle aux hautes
  lumières or (le marine domine toujours, l'or n'est que dans les blancs). (2) Desktop : panneau à droite (46 %),
  arête gauche en biais (recul de 9vw en haut) portant un liseré or de 3 px, posé SOUS la nav fixe avec le même
  retrait de 14 px qu'au-dessus d'elle ; le texte s'arrête 48 px avant le pied de l'arête, le titre passe ainsi sur
  2 lignes. (3) Sous 900 px : bande pleine largeur 16/9 sous le texte, arête haute à la pente maison 2.3vw avec le
  même liseré. (4) Emblème filigrane de l'en-tête retiré (la photo est la matière, et le logo de la nav est dans le
  même écran : règle « une seule occurrence du monogramme »). (5) Retirée à l'impression. Poids : 38 Ko AVIF en
  desktop, 17 Ko en téléphone, 40 Ko en tablette DPR2 (version 1600 px ajoutée après mesure : la bande fait 900 px de
  large à 900 px de viewport). **Deux défauts attrapés à la vérif, pas dans le code** : la photo démarrait à top 0 et
  le CASQUE, le sujet, passait derrière la nav ; en téléphone le `top: 98px` du desktop s'appliquait aussi à la bande
  en `position: relative` et la décalait de 98 px hors de l'en-tête (mesuré : bas de la photo à 683 pour un en-tête
  de 585). Vérifs : 12 largeurs de 320 à 1680, 0 débordement, 0 erreur console, bonne source servie à chaque palier,
  arête zoomée au pixel (aucun jour entre liseré et photo). Outillage : le serveur de prévisualisation est refusé en
  run automatique et `file://` bloque les polices (CORS), donc vérif par Playwright avec `page.route` qui sert le
  dépôt sous un faux hôte http (script réutilisable dans le scratchpad du jour, recette en mémoire).

- 2026-09-30 ter (HORS ROUTINE, retours de Thomas) : (1) **Liens MyCitee** : Thomas les disait faux. Les 228
  publications de @myciteemedia parcourues : seules 2 parlent de lui et c'étaient bien celles du site. Le vrai défaut,
  trouvé en REGARDANT Instagram connecté sur ordinateur : un lien `/reel/ID/` ouvre le fil Reels (`/reels/ID/`), qui
  enchaîne aussitôt sur la vidéo d'un autre compte ; sur téléphone l'appli ouvre le bon reel, d'où « marche sur
  téléphone, pas sur ordi ». Liens passés en `/p/ID/` (page de la publication, reste en place), vérifiés connecté et
  non connecté, ordinateur et téléphone (commit 8309a5d). **Règle : tout lien vers une vidéo Instagram s'écrit en
  `/p/`, jamais en `/reel/`.** (2) **Flèches ↗ en émoji sur iPhone** : ni Bebas ni Inter n'ont le glyphe, iOS le
  prenait dans sa police d'émojis (carré bleu). Les 5 flèches (4 dans « Ils parlent de nous », 1 sur la tuile « Tout
  voir » de pilote.html) deviennent un SVG maison `.fl` dans styles.css : trait diagonal + équerre d'angle or, trait
  carré calé sur la Bebas Bold, glissé de 3 px au survol, coupé en mouvement réduit (commit acc9126). La routine
  maj-feed-insta-site a reçu la consigne de ne pas toucher cette flèche.

- 2026-09-30 bis (HORS ROUTINE, demande directe de Thomas : « le tracé est un peu mince et fade », il veut
  l'impression d'un FLUX, comme si plusieurs roues de Caterham étaient passées, avec la suite Adobe ; aperçu vidéo
  validé par lui avant mise en ligne). **L'intro change de langage : le filet or de 3,5 px et sa comète deviennent
  six traces de pneus**, trois voitures qui viennent de passer, deux en blanc cassé discret puis la 47 en or. La
  sculpture est la VRAIE, relevée sur la photo du pneu de la Caterham du test day (semi-slick, 2 rainures
  circonférentielles, encoches obliques courtes le long des rainures). Dessin dans Illustrator par script (3 nervures
  fermées à bords courbes par pneu, environ 200 encoches, fichier `traces-intro.ai` éditable), grain de gomme en amas
  fait dans Photoshop (bruit gaussien, flou, niveaux), assemblage en un SVG animé autonome
  `assets/img/intro-traces.svg` : une révélation par voiture (0 / 0,15 / 0,32 s, 0,82 s chacune), fondu d'entrée et
  de sortie de chaque trace, grain en motif. Il remplace le SVG inline par une `<img>`, préchargée seulement quand
  l'intro joue. Poids : 81 Ko (36 Ko gzip), une fois par session ; la 1re version pesait 151 Ko, allégée en réduisant
  les points des bords (40 → 14 par bord) et en retirant les encoches hors du cadre. Mesures : 60 images/s, un seul
  accroc de 140 ms au décodage du fichier, avant tout mouvement ; 0 erreur console ; la 47 finit à ~1 s, soit
  0,7 s de pose avec l'emblème avant la sortie (la 1re version finissait juste avant la sortie, resserrée). Sur
  téléphone, les traces font une bande diagonale sous l'emblème. Sources, scripts et vidéo d'aperçu sur le T7 :
  `Communication/Refonte design site/Intro traces (30-09)/`. **Pièges** : l'effet Outline Stroke n'a pas pris en
  script (Illustrator a rempli le tracé ouvert), d'où les nervures construites en formes fermées ; un SVG servi en
  `<img>` joue ses animations CSS mais ne charge rien d'externe (grain en data URI).

- 2026-09-30 (routine, AXE B : audit, dimension **QUALITÉ VISUELLE / BORDS D'IMAGES**, pas refaite depuis le 04/08,
  donc jamais depuis la refonte v3 et ses DÉTOURAGES posés sur fond marine ou vert ; 27/09 C, 28/09 A, 29/09 B).
  T7 monté, `git pull` : à jour. Périmètre : les 96 images référencées par les 5 pages (plus `collage-origines` de
  styles.css). Méthode du 04/08 étendue aux fichiers à transparence : (1) scan des bords des photos (suites de lignes
  uniformes très sombres ou très claires) ; (2) pour les 6 détourages, mesure du LISERÉ : part des pixels du bord,
  une fois composés sur leur vrai fond de page, plus clairs que le fond ET que l'intérieur voisin du sujet ; îlots
  d'alpha détachés ; alpha non nul sur le cadre du fichier ; (3) les 5 pages rendues en pleine hauteur (Playwright +
  Chrome, 1280 et 390, DPR 2) et REGARDÉES par zones, bords zoomés x3 à x6. 0 erreur console, 0 image cassée.
  **1 DÉFAUT RÉEL, CORRIGÉ (commit 8a9bc92)** : le détourage de Thomas debout (hero de l'accueil, premier écran du
  site) portait un **liseré gris clair de 1 px tout autour de la combinaison sombre**, reste du ciel d'Alès dans les
  pixels semi-transparents du bord : 43,6 % des pixels de bord trop clairs, contre 9 à 15 % pour les autres détourages
  (l'anticrénelage normal). Sur le marine, la silhouette lisait « autocollant découpé ». Remède : décontamination des
  couleurs de bord depuis le master étalonné (`v3 - prototype (23-09)/a/thomas.webp`, 738 px, identifié comme la vraie
  source du fichier publié par comparaison au pixel, alors que le PNG `detourage-thomas-debout.png` n'est PAS étalonné),
  en ne touchant QUE les pixels à la fois semi-transparents et plus clairs que l'intérieur voisin (la couleur prise
  est celle du sujet à 2 px vers l'intérieur) : le reflet du col et le gant blanc restent intacts. Alpha inchangé,
  donc silhouette identique au pixel. Redimensionnement en alpha prémultiplié. Liseré : 43,6 % → 10,3 % (desktop),
  25 % → 2 % (mobile). Fichiers un peu plus légers : 155 Ko → 147 Ko pour les 4 variantes. Vérifié rendu à 1280, 1024 et
  390 (source AVIF servie, ratio affiché = ratio du fichier, avant/après regardé zoomé).
  **SUSPECTS RÉFUTÉS après examen** : `embleme-3d` (34 % de bord clair = le biseau éclairé du rendu 3D, voulu) ;
  `hero-car47-m` (« poussières » = arceau et rétro fins, une seule composante connexe) ; `hero-1987` (alpha résiduel
  ≤ 34 sur le cadre du fichier, invisible sur le vert, contrôlé en bandes surcontrastées) ; `pilote-regard-p` (bande
  claire basse = carrosserie floue, et sous la bande cinéma) ; `pilote-simu` (fond low-key, déjà réfuté le 04/08) ;
  `frise-feed` (bande sombre en haut = piste filée du panoramique) ; logos partenaires sur fond blanc = cellules
  blanches, aucun cadre visible ; logos PNG serrés au bord = cadrage voulu.
  **Laissé en l'état, noté** : les deux karts du diptyque ont un léger liseré clair sur les pneus (~10 %, au niveau du
  bruit d'anticrénelage). `hero-2024` n'a plus de master retrouvé sur le T7 : une reprise se ferait depuis le fichier
  publié, donc une génération de compression de plus, pour un gain à peine visible. Pas fait. **Écarté** : décontaminer
  TOUS les pixels semi-transparents (1er essai) : le reflet du col virait en tache noire, d'où le filtre « plus clair
  que l'intérieur seulement ».

- 2026-09-30 (HORS ROUTINE, suite de l'audit des liens du 29/09) : **la question Facebook du 24/08 est RÉGLÉE, rien
  n'a changé sur le site.** Thomas a activé lui-même, dans Paramètres et confidentialité > « Comment les autres peuvent
  vous trouver et vous contacter », le réglage « moteurs de recherche en dehors de Facebook ». Le basculement par la
  routine avait été refusé par le garde-fou de Claude Code : les réglages d'un compte personnel restent à Thomas.
  Vérifié juste après depuis un Chrome vierge, sans session : `facebook.com/thomas.pne.9` passe de 400 et « Ce contenu
  n'est pas disponible » à **200 avec le profil affiché** (og:title « Thomas Papone », bio « Driver / For TPRacing »,
  couverture, photo, intro, publications), derrière le bandeau cookies que Facebook impose à tout visiteur européen. Les
  7 liens Facebook du site (pied des 5 pages, puce du hero et `sameAs` du JSON-LD de pilote.html) mènent donc enfin
  quelque part. Écarté : un lien `fb://`, qui ne marche que si l'appli est installée et reste mort sur ordinateur ; le
  lien https actuel ouvre déjà l'appli sur téléphone. **Remarque pour Thomas** : l'intro désormais publique affiche
  encore « BUT Techniques de Commercialisation, IUT Le Creusot » et « Habite à Le Creusot ».

- 2026-09-29 (routine, AXE B : audit, dimension **LIENS INTERNES ET EXTERNES**, pas auditée depuis le 24/08, donc
  jamais depuis la refonte v3 du 23/09 ; 26/09 A, 27/09 C, 28/09 A). T7 monté, `git pull` : à jour. Périmètre :
  5 pages, 251 refs internes (liens, srcset, posters, CSS inline, JS), 46 URL externes uniques (143 occurrences),
  plus styles.css, manifeste, sitemap, robots, llms.txt. **Interne 100 % propre** : 0 fichier absent, 0 ancre
  morte (la 404 en chemins absolus `/` comprise), 0 asset manquant dans le JS ; canonical et og:url justes sur
  les 4 pages indexables, 404 en `noindex, follow` et vraie réponse 404 en prod, les 2 fichiers Search Console
  répondent 200. **Externe** : tous en 200 sauf Facebook (400 anonyme) et le LinkedIn perso (999, anti-robot
  normal) ; tous les `target="_blank"` portent `rel="noopener"`. Méthode du 24/08 appliquée, car un 200 ne dit pas
  où l'on arrive : les 13 tuiles partenaires comparées au titre et au texte de leur site (toutes chez le bon
  partenaire), les 2 articles Le Progrès parlent bien de Thomas, YouTube, Twitch, TikTok et la page LinkedIn de
  l'asso sont les bons comptes, et les 5 publications Instagram (3 posts du feed de pilote.html, 2 reels MyCitee
  de l'accueil) lues une à une via leur page `/embed/captioned/` dans le navigateur (curl et headless ne rendent
  que la coquille, taille identique pour les 5). Libellés internes comparés au titre de la section d'arrivée :
  tous cohérents. **1 correctif (commit d4aea0a)** : la tuile Midas Lyon Tête d'Or, classée « sans site » le
  24/08, a une page officielle sur midas.fr ; le 24/08 l'avait ratée parce que midas.fr renvoie 403 à curl.
  **Leçon** : un 403 sur un outil en ligne de commande ne veut pas dire « pas de site », il faut ouvrir la page
  dans un vrai navigateur avant de conclure. Tuile liée sur le modèle exact des 13 autres, cellule mesurée
  identique à ses voisines en 375 et 1280, 0 erreur console. **Examiné et gardé** : « Devenir partenaire » mène à
  `#partenaires` dans la nav et à `contact.html` dans le mur ; c'est un parcours (le pitch, puis le contact), pas une
  incohérence. **Fausses pistes** : `amsrenova.com` (homonyme francilien), les DMPI trouvés (homonymes). **Toujours
  ouvert, rappel** : la question Facebook du 24/08 (profil en cul-de-sac pour qui n'est pas connecté ; le
  navigateur de la routine est connecté à ton compte, mais un Chrome anonyme revérifié le 29/09 affiche toujours
  « Ce contenu n'est pas disponible pour le moment » derrière le bandeau cookies : le défaut est CONFIRMÉ, inchangé).

- 2026-09-28 bis (retour de Thomas sur la routine du matin) : **le poste de pilotage est RETIRÉ du site.** Son mot :
  « la créativité pour la photo est bonne mais pas pertinent de mettre ça, je n'ai pas encore la voiture ». Un plan de
  l'habitacle laisse croire qu'il a déjà la Caterham et qu'il la prépare, alors que la saison est encore à financer.
  `git revert` du commit 60eb757 : la section « Le projet Caterham » revient exactement à son état du 27/09, les 6
  images sortent du dépôt (copies dans `Communication/Refonte design site/Images retirées du site (28-09) poste de
  pilotage/`). **Règle pour la suite** : la Caterham se montre comme l'OBJECTIF (test day daté, projet, saison à venir),
  jamais comme un acquis. Les idées de veille « montrer la machine » attendent qu'il ait réellement la voiture.

- 2026-09-28 (routine, AXE A : complétude + finition, l'item « plan de détail de la Caterham » de la veille du 27/09,
  non bloqué par Thomas et laissé pour un jour où le T7 serait monté ; 26/09 A, 27/09 C). T7 monté, dépôt à jour
  (`git pull` : rien à rapatrier). Commit 60eb757, build `built`, index.html et les images identiques dépôt/prod (shasum), rendu en ligne capturé. **Choix de la photo** : les 71 fichiers du test day d'Alès passés
  en planche contact. Le bon plan n'était pas dans les HEIC de Thomas mais dans les photos du Samsung de Patrice :
  `Samsung Patrice/20260716_114549.jpg`, le tableau de bord vu du baquet (compteurs Caterham, coupe-circuit rouge,
  chrono AiM Solo 2, et le pommeau gravé « 1 3 5 / CATERHAM / 2 4 R »). C'est littéralement la « grille en H » du
  chiffre juste au-dessus. **Fait** : une figure `.poste` sur toute la largeur de la section, sous les deux colonnes,
  biseautée sur les deux coins comme la photo voisine. Un viseur en brackets or (le vocabulaire des cadres photo du
  site) se cale sur le pommeau avec l'étiquette « Grille en H », et la légende « Le poste de pilotage / Pôle Mécanique
  d'Alès / 16 juillet » occupe le vide sombre du côté passager, en bas à droite. Deux recadrages : 2:1 au-dessus de
  700 px (1200w et 2340w), portrait 4:5 en dessous (1080w, cible téléphone DPR 3). Le viseur est placé en % de
  l'image, avec ses coordonnées propres à chaque recadrage, mesurées sur le fichier final à 1:1. Étalonnage maison du
  22/09 (point noir et point blanc mesurés sur la zone recadrée, gain 1,13 donc sous la borne de 1,35, S douce, ombres
  vers le marine, vibrance réservée aux tons moyens) puis point noir resserré de 3 % : la photo de téléphone sortait
  avec des noirs levés (5e centile à 0,051 contre 0,020 pour `academy-volant`), elle en est maintenant à 0,022. Poids :
  107 Ko d'AVIF en 2340, 24 Ko en 1200, 57 Ko en portrait, en `loading="lazy"`. **Vérifs** : 13 largeurs de 320 à 1680,
  source servie la bonne à chaque fois (portrait jusqu'à 700, 2:1 dès 701), ratio affiché égal au ratio du fichier,
  aucun enfant de la figure hors de son cadre, 0 erreur console. **Défaut attrapé en vérif** : de 701 à ~900 px,
  l'étiquette « Grille en H » passait sous le titre de la légende. Entre 701 et 1023 elle se pose désormais AU-DESSUS
  du viseur. Le seul élément qui dépasse la largeur d'écran est le kart animé de la section histoire (préexistant,
  rogné exprès par `overflow-x: clip`). **Écartés** : une trame ou un duotone sur la photo (la règle du 10/08 réserve
  le duotone aux montages de marque, ceci est une photo de reportage) ; animer le viseur au défilement (ce qui ne bouge
  pas compte aussi, et la section a déjà ses tracés de circuits animés). **Point à regarder par Thomas** : l'écran du
  chrono reflète une silhouette (sans doute Patrice qui prend la photo) ; si ça le gêne, je l'éteins sur le fichier.

- 2026-09-27 (routine, AXE C : veille par captures, angle neuf **LA MACHINE**, comment un constructeur ou un
  pilote présente son objet ; dernière veille le 21/09, puis A 22/09, B 23 et 24/09, A 26/09). T7 monté au départ
  puis **démonté en cours de routine** : la journée s'est finie depuis un clone du dépôt dans le scratchpad, la
  copie du T7 sera donc en retard d'un commit (faire `git pull` dans « Site TPRacing » au prochain branchement).
  Cinq sites regardés en 1280 et 390 (Ginetta, Ligier, Ressence, Lando Norris, Singer), cinq morts ajoutés à la
  liste. Détail dans « Idées de la veille 27/09 » du backlog. **Fait le jour même** : le hero de pilote.html, où la
  ligne « Saison 2027 / Pilote 47 » tombait sur la couture de la bande cinéma basse (bande en vh, marge en px) ; le
  47 était tranché sur téléphone et coupé en son milieu à 1440x900. Texte désormais calé sur la bande par une
  variable commune, 30 px au-dessus de la couture à toutes les tailles (8 mesurées de 320x568 à 1920x1080) ;
  0 débordement, 0 image cassée à 320, 375 et 1280. Seul pilote.html a changé (CSS de son `<style>`, aucune
  ligne de la section Instagram). **Question pour Thomas** : pour l'idée « signature en or » (vue chez Lando
  Norris), pourrais-tu envoyer un scan ou une photo nette de ta signature (stylo noir épais, feuille blanche) ?
  Rien ne sera publié sans ton accord.

- 2026-09-26 bis (HORS ROUTINE, feu vert de Thomas « tu peux faire ce que t'as à faire »). (1) **La Caterham
  du hero passe au détourage Photoshop** (commit 43293d7, build `built`, 4 fichiers identiques en prod) :
  Photoshop répondait de nouveau, « Sélectionner le sujet » lancé par script sur IMG_2130, en arrière-plan,
  sans prendre la main sur l'écran. Comparé côte à côte au masque GrabCut du matin, il gagne partout :
  arceau complet et continu, rétroviseur gauche entier (le masque du matin l'écornait en haut à gauche),
  rétro droit avec sa vraie tige, bâche nette, zéro grillage, dessous de caisse vide. Couleurs prises du
  master (la retouche 47 est intacte), bords décontaminés, 142 Ko WebP / 96 Ko AVIF en 1640, 46 / 31 Ko en
  760. Master archivé à côté des deux autres : `detourage-caterham47-v3-photoshop-26-09.png`. Vérifié en
  Playwright (1280 en DPR 2, 375 en DPR 3) : 0 erreur, 0 requête en échec. (2) **Ménage des fichiers
  inutilisés PRÉPARÉ, NON PUBLIÉ** : 51 fichiers qu'aucune page, feuille de style ou script ne référence
  plus (galerie-*, teaser-pilote*, hero-2020*, heritage-1980*, feed-racing*, karting-pluie*,
  partenaires-stickers*, pilote-regard-m*, video-poster.webp, et les deux vidéos SERA
  `assets/video/sera-roulage*.mp4`, 8,9 Mo au total). Copies vérifiées au md5 dans
  `Communication/Refonte design site/Images retirées du site (26-09)/` (galerie-leader et karting-pluie
  n'ont pas d'original connu, l'archive est leur seule copie hors du dépôt). Les 5 pages contrôlées sans
  ces fichiers (0 image cassée). Le commit a été bloqué par le garde-fou du mode automatique : dépôt remis à
  l'identique, rien n'est parti. **Réponse de Thomas : « oui fais ».** Liste recalculée à l'instant (identique), archive revérifiée au md5
  (51/51), 5 pages recontrôlées en 1280 et 375 (0 image cassée), commit 657eebe, build `built` : les pages
  répondent 200, les fichiers retirés 404 (vidéos SERA comprises).
  Les deux logos secondaires PNG sont gardés dans tous les cas (possible usage hors du site).

- 2026-09-26 (routine, AXE A : finition, l'item « Reste à faire » laissé le 23/09 bis : **le détourage
  final de la Caterham du hero** ; 21/09 C, 22/09 A, 23 et 24/09 B, pas de passage le 25/09). T7 monté,
  commit f2740ac, build `built`, les 4 fichiers identiques en prod (md5). **Constats au zoom sur l'ancien fichier** : tube supérieur gauche de l'arceau en
  morceaux, bâche roulée déchiquetée, rétroviseur droit absent, un pan de grillage du box et l'extincteur
  rouge du mur gardés entre les tubes, et surtout un **liseré clair tout autour de la voiture** (bords
  semi-transparents d'Apple Vision qui gardaient la couleur du béton), visible sur le fond marine de l'aile
  arrière et du pneu avant. **Méthode** : la source n'était pas IMG_2131 comme supposé mais **IMG_2130**
  (recalage SIFT : décalage 133, 1127, échelle 1, écart moyen 1/255), la retouche 47 est donc conservée
  telle quelle ; zone de l'arceau reprise par **GrabCut OpenCV** amorcé sur les structures sombres épaisses
  (ouverture 17 px, le grillage disparaît) et la bâche brune, zones de fond forcées pour le poteau et le
  grillage, casque repris de l'ancien masque, rétro droit redessiné (tête arrondie, tige, câble,
  suréchantillonné x4) ; puis bords resserrés et **décontaminés** (chaque pixel de bord prend la couleur du
  pixel opaque le plus proche). Réduction en alpha prémultiplié. Poids : 146 Ko WebP / 96 Ko AVIF en 1640,
  47 / 32 Ko en 760, soit 12 à 16 % de MOINS qu'avant. Master neuf archivé à côté de l'ancien (non écrasé) :
  `Communication/Refonte design site/v3 - prototype (23-09)/detourage-caterham47-v2-26-09.png`.
  **Vérifs** : les 4 fichiers regardés sur marine ET sur l'or de l'emblème, hero local capturé en 1280 et
  en DPR 2 (arceau net sur la plaque or, rétro droit devant la combinaison de Thomas, naturel). **Fausse
  piste** : Photoshop « Sélectionner le sujet » par script n'a pas répondu (AppleEvent en attente, Thomas
  était sur un jeu plein écran, on n'a pas touché à l'interface) : si une fenêtre Photoshop reste ouverte
  sur `src_crop.png` au retour, elle vient de là et peut être fermée sans enregistrer.

- 2026-09-24 (routine, AXE B : audit, dimension **RENDU À TOUTES LES LARGEURS, 320 à 1680**, jamais
  passée sur le squelette v3 mis en ligne la veille ; 23/09 était un jour B SEO, 22/09 A, 21/09 C).
  5 pages x 11 largeurs (320, 360, 390, 414, 600, 768, 900, 1024, 1280, 1440, 1680) mesurées vue par
  vue et regardées en capture. **7 défauts trouvés et corrigés le jour même** (détail dans « Constats
  de l'audit RENDU » du backlog) : hero et Caterham Academy rognés à 320 (piège `1fr` = `minmax(auto,
  1fr)` avec des titres en `nowrap`), titre « Le volant se transmet » qui chevauchait le récit de 320 à
  900, montage du hero minuscule entre 901 et 1279, titres de la page pilote hors écran à 320, année
  2026 hors de sa plaque à 1024 et 1280, photos de la frise floues sur téléphone (nouvelles versions
  portrait `-p`, +6 fichiers AVIF/WebP, 252 Ko d'AVIF au total mais seulement sur téléphone et en
  remplacement des `-m`), cible tactile des mentions légales. Commit 492d0ae, build `built`, marqueurs
  vérifiés en prod (41vw dans l'accueil, `frise-2015-p` dans la page pilote, CSS du pied à jour).
  Vérif finale : 55 combinaisons page x largeur, 0 erreur, 0 échec réseau, 0 débordement, 0 titre
  rogné ; 1280 regardé inchangé. **Piège noté** : un profil Chrome réutilisé sert l'ancien HTML et CSS
  en cache (le serveur local envoie Last-Modified), le 1er contrôle après correctif disait « rien n'a
  changé » : `Network.setCacheDisabled` obligatoire dans le script de mesure.

- 2026-09-23 ter (HORS ROUTINE, retours de Thomas sur la v3 en ligne) : (1) **SERA n'est plus cité
  nulle part** (« c'étaient des entraînements pour la FEED Racing, on ne les met pas en avant ») : étape
  retirée de la frise, rail, métas et llms.txt ; le hero de la page pilote passe sur le regard dans le
  casque FEED (Magny-Cours, 30/07/2024), la carte de partage og-pilote aussi. (2) **Accueil, « Le volant se
  transmet »** : le kart de 2020 (Tony Kart blanc et vert) est remplacé par le **Gold Kart bleu et jaune,
  plaque 47, stickers des partenaires**, shooting du 09/03/2024 (IMG_3469, détouré), étiquette 2026 à la demande de Thomas (« j'ai toujours ce même kart, ça fait plus actuel »). Même
  Gold Kart en petite photo de l'étape karting de la frise, qui prend l'aplat ROUGE (tenu avant par SERA).
  (3) Versements 2026 des partenaires : Thomas ne les a pas tous, l'ordre reste calculé sur 2022 à 2025.
  (4) Photo de 2015 : pas nécessaire, l'étape reste telle quelle. Vérifs : accueil et pilote en 1280 et
  375, 0 erreur, 0 image cassée, 0 débordement.

- 2026-09-23 bis (HORS ROUTINE, demande directe de Thomas, REFONTE v3 validée sur prototype : « vas-y je
  valide, on va améliorer au fur et à mesure »). Point de départ : « la présentation, j'aime pas trop, les
  éléments graphiques font encore trop IA, et les photos de l'accueil ne montrent que du karting alors que
  je vais faire un championnat en Caterham ». **Méthode nouvelle, à garder** : (1) planche d'inspirations
  capturées (22 sites visités, 11 présentés, Thomas vote : OUI McLaren Racing, Caterham Cars, Nick Ho,
  Charles Leclerc, Type 7 ; NON Singer, Spyker, Palomino, Pas Normal Studios, jugés trop haut de gamme
  ou trop chargés), (2) maquettes, (3) prototype cliquable publié en Artifact, (4) retours, (5) intégration.
  **CE QUI CHANGE, 5 pages** :
  - **Barre de menu** (styles.css, les 5 pages) : plaque blanc cassé flottante, logo COULEUR dégradé,
    coin biseauté, bouton or collé au bord. Liens : L'association (#histoire), Le projet Caterham
    (#academy), Le pilote, Contact, Devenir partenaire. Rubriques validées par Thomas.
  - **Damier retiré presque partout** (« trop de damier ») : arête diagonale, liseré des cartes, pointe
    de la ligne de course, page en cours de la nav, liseret de la 404 passent en filet or.
  - **Accueil** : hero « Cap sur la Caterham » = MONTAGE (emblème TP en aplat or, Thomas casqué et la
    Caterham du test d'Alès détourés, plaque retouchée en 47 sur le capot ET sur le flanc), flou de
    vitesse SVG à l'arrivée et au défilement rapide, parallaxe douce ; « Le volant se transmet » en
    scène collante blanc et VERT (les karts de 1987 et 2020 se rejoignent) avec la phrase des couleurs ;
    la Caterham Academy avec les VRAIS tracés des 5 circuits 2026 (OpenStreetMap, dessinés au
    défilement) et 3 chiffres ; revue de presse en lignes (Le Progrès x2, MyCitee) ; partenaires autour
    du logo, logos d'origine, **ordre = soutien cumulé puis versement le plus récent** (docx de Patrice,
    2022 à 2025) + les 3 arguments partenaires + « 18 entreprises depuis 2022 / 4 présentes à chaque
    saison » ; contact avec l'email et le LinkedIn de l'association. Retirés : galerie, bande chiffres,
    disciplines en 3 cartes, bandeau défilant, teaser pilote.
  - **Pilote** : hero plein cadre (le regard, SERA 27/03/2024) aux bandes cinéma, point rouge « Saison
    2027 : Caterham Academy », 47 ; réseaux ; **le parcours en frise inversée**, cartes collantes qui se
    recouvrent, rail des étapes : 2026 Caterham (16/07, Alès), 2026 Simu (« préparer la Caterham », choix
    de Thomas), 2024 FEED (30/07, Magny-Cours), 2024 SERA (vidéo de roulage, aplat ROUGE), 2020 karting,
    2015 Actua ; « Tout a commencé en 1987 ». **Section « Les derniers posts » reprise à l'identique**
    (markup, CSS et scripts), la routine du feed continue de la réécrire.
  - Cartes de partage og-accueil et og-pilote refaites (voiture n°47 / le regard), métas mises à jour,
    llms.txt et sitemap à jour.
  **Vérifs** : 5 pages x 1280 et 375, 0 erreur console, 0 requête en échec, 0 image cassée, 0
  débordement (hors emblèmes décoratifs rognés exprès), sans JS et en mouvement réduit regardés en
  capture, vidéo SERA qui démarre à l'écran. Photos vérifiées par EXIF (Le Castellet 2024 écarté : Thomas
  y était spectateur). **Questions pour Thomas** : (a) les versements 2026 des partenaires (le fichier
  Suivi_Partenaires_TPRacing.xlsx a disparu du Bureau) ; (b) une photo de 2015 où on le reconnaît ;
  (c) l'année des premiers roulages à Pont d'Ain. **Reste à faire** : ~~détourage final de la Caterham
  sous Photoshop (quelques miettes derrière l'arceau au zoom)~~ FAIT le 26/09 (voir Journal), retrait des images devenues inutiles
  (galerie, teaser, etc., gardées pour l'instant).

- 2026-09-23 (routine, AXE B : audit, dimension **SEO TECHNIQUE + résultats Google réels**, pas
  auditée en profondeur depuis le 06/08 ; 21/09 était un jour C, 22/09 un jour A, dernier jour B le
  16/09). T7 non monté, travail sur clone GitHub dans le scratchpad. Commit a5325ac.
  **RÉSULTATS GOOGLE RÉELS (Chrome connecté, google.fr)** : le site est **1er sur « TPRacing »** (devant
  deux homonymes moto, une SARL de Replonges et un club du Tarn) et **1er et 2e sur « Thomas Papone
  pilote karting »** (accueil puis pilote.html, devant kartcom, Instagram, Le Progrès, LinkedIn).
  `site:tpracing.github.io` ne sort plus que l'accueil, mais pilote.html sort bien en recherche
  nominative : l'opérateur `site:` est approximatif, ne pas conclure à une désindexation sur lui seul.
  Google affiche encore pour pilote.html le titre avec tiret cadratin retiré le 18/07 : la page n'a
  pas été réexplorée depuis deux mois. **Search Console** : 2 pages dans l'index, 0 non indexée, aucun
  problème sur 90 jours ; 3 mois de performances = **29 clics, 92 impressions, CTR 31,5 %, position
  moyenne 4,1**, requêtes « tpracing » (18 clics / 29 impressions) et « papone ». Le sitemap reste en
  « Impossible de récupérer », **dernière lecture toujours le 4 août** (sept semaines sans relecture),
  alors que le fichier servi est irréprochable (200, `application/xml`, sans BOM, identique pour l'UA
  Googlebot, revérifié ce jour). contact.html et mentions-legales.html ne sont toujours pas découvertes.
  **CORRIGÉ AUJOURD'HUI** :
  1. **Préchargement hérité de l'ancien hero** : l'accueil préchargeait `embleme-3d.webp` en
     `fetchpriority="high"` à CHAQUE visite, alors que depuis le hero « La transmission » l'emblème ne
     vit plus que dans l'intro (une fois par session). Sur toutes les visites suivantes, il passait
     devant les deux karts, la vraie image principale, et se téléchargeait pour rien (21 Ko). Le
     préchargement est maintenant injecté par le script de décision de l'intro, seulement quand elle
     joue, et l'image de l'intro passe en `loading="lazy"` (un `display:none` ne se charge alors pas).
     Mesuré par le protocole DevTools : 1er passage = emblème chargé, intro regardée en capture à 1,2 s
     (tracé + emblème) ; 2e passage 1280 et 390 = aucune requête d'emblème, les deux karts en priorité
     High, 0 erreur console, `scrollWidth == innerWidth`.
  2. **Code mort de l'intro** retiré : la recherche de `.hero .embleme-3d` et le bloc qui révélait
     `.hero .visuel` visaient des éléments supprimés le 22/09 ; la cible est directement le logo de la nav.
  3. **Alts du hero** : « kart numéro 19 » et « kart numéro 20 » citaient deux numéros qui ne sont pas le
     47, contre la règle du site. Retirés (« au volant de son kart, Championnat de France 1987 » ;
     « au volant de son kart sous la pluie, Château-Gaillard 2020 »). Règle durcie dans la DA.
  4. **lastmod du sitemap** : pilote.html, contact.html et mentions-legales.html affichaient toujours le
     08/08 alors qu'elles ont changé depuis (12/09, 22/09 et 08/09, dates des derniers commits). Un
     lastmod juste est le seul signal de réexploration que le site peut envoyer sans Search Console.
  **LAISSÉ, avec motif** : resoumettre le sitemap et demander l'indexation de contact.html et
  mentions-legales.html dans Search Console. C'est une action sur le compte, hors mandat de la
  routine automatique ; **question pour Thomas** : je peux le faire à ta prochaine session (ou toi :
  Search Console > Sitemaps > supprimer puis renvoyer `sitemap.xml`, et Inspection de l'URL >
  Demander l'indexation pour les deux pages). `pilote.html` porte encore « dossard 32 » dans un alt du
  feed Insta : section de la routine du feed, déjà consigné au backlog le 08/08, non touché.
  **Vérifié sain** : 5 pages en 200, 1 h1 par page, aucun niveau sauté, 7 blocs JSON-LD reparsés sans
  erreur, canonicals justes, titles 27 à 65 caractères, descriptions 102 à 145, `noindex` sur la 404
  seulement, aucune image sans alt (les 2 `<img>` nus de pilote.html sont dans un commentaire).

- 2026-09-22 ter (HORS ROUTINE, demande directe de Thomas : « le site paraît encore très IA »,
  commit 647216d) : **nouveau hero de l'accueil, « La transmission »**, maquetté dans Figma
  (fichier « TPRacing - Refonte design du site », https://www.figma.com/design/84rsHQUMl4rHmUk8cIDsPh ,
  page Hero accueil, 2 directions + mobile + le hero d'avant pour comparer), direction A validée
  par Thomas avant toute ligne de code. Patrice 1987 (Championnat de France, kart n°19) et Thomas
  2020 (Château-Gaillard, kart n°20), de face, détourés sur les originaux pleine définition,
  posés en diptyque sur le marine ; titre à 6,78vw ; appel en contour or en fin de première
  ligne dès 1240 px ; frise verticale sur téléphone. Le paragraphe et l'emblème 3D quittent le
  hero ; l'emblème reste dans l'intro, qui atterrit maintenant sur le logo de la nav. Poids :
  165 Ko d'AVIF pour les deux karts en desktop (contre 21 Ko pour l'emblème), justifié, c'est
  l'image de marque. Vérifs : 13 largeurs de 320 à 1680 = 0 débordement, 0 image cassée, 0 ratio
  faux, 0 texte rogné, 0 chevauchement entre titre, actions et légendes (mesuré sur l'ENCRE des
  lignes, pas sur leur boîte), 0 erreur console ; 4 autres pages en 390 et 1280 ; sans JS,
  mouvement réduit et impression regardés en capture ; intro filmée image par image à 1680.
  Défauts corrigés en cours de route : lien collé à « TRANSMET » à 1280, légende 2020 sur le
  casque, légendes qui se chevauchaient entre 601 et 789 px, coupure nette de la gerbe d'eau sur
  mobile, et le saut des karts pendant leur apparition (voir la DA). **Prochaine étape proposée à
  Thomas : les quatre rangées de trois cartes identiques de l'accueil**, même méthode.

- 2026-09-22 bis (HORS ROUTINE, demande directe de Thomas en session : « améliore le site
  sachant que je t'ai lié à Figma, tu peux allier la suite Adobe, Figma pour faire un site
  encore plus design ». Chantier choisi avec lui parmi quatre propositions : LA MATIÈRE
  PHOTOGRAPHIQUE. Commit 4121fc9) : les dix photos de reportage du site étaient publiées
  telles que sorties du boîtier, de dix journées de course différentes, donc dix rendus qui
  ne faisaient pas famille. Mesure AVANT tout geste (luminance, 5e centile, saturation,
  couleur des ombres, part de vert vif) : deux intruses, `galerie-pluie` (délavée, aucun
  noir, saturation 9,1 % contre 23 pour ses voisines) et `feed-racing` (aucune haute lumière,
  saturation 50,9 %). Geste : un étalonnage maison commun, détaillé au journal de DA, qui
  ramène les dix à une même cible sans changer leur RÉGIME (pas de duotone, le kart garde ses
  couleurs ; héritage, teaser et collage non touchés, règle du 10/08 intacte). Travail fait
  sur les ORIGINAUX pleine résolution, pas sur les webp publiés : les sources ont été
  retrouvées sur le T7 par signature d'image (1035 photos indexées, 7 trouvées avec une
  erreur quasi nulle) et les cadrages d'origine reconstruits par corrélation (erreur ≤ 0,007),
  ce qui évite une génération de compression. Résultat mesuré : le site est **30 Ko plus
  léger** qu'avant (950 Ko d'AVIF contre 980) avec des images plus détaillées. Vérifs : rendu
  REGARDÉ à chaque étape (planche avant/après des 7 photos de galerie, zooms à 100 % sur le
  casque et sur le carénage pour les halos, planche des 3 cartes disciplines), 4 mesures de
  page (accueil et pilote en 390 et 1280) = 0 image cassée, 0 ratio faux, 0 erreur console,
  `scrollWidth == innerWidth`. **Trois défauts attrapés en cours de route et corrigés** :
  la vibrance faisait virer au magenta le bruit des zones sombres (combinaison du pilote) ;
  le normalisateur de niveaux détruisait la photo studio du simulateur en étirant son fond
  bleu nuit vers le gris ; le calmage du vert devait se régler par image et non globalement.
  **Sur la demande d'outils : les tools Adobe refusent toute url externe** (« URL domain not
  whitelisted » sur tpracing.github.io) et ne peuvent pas lire un chemin local, donc le
  pipeline a été écrit en PIL/numpy. Figma répond (compte de Thomas, plan starter, siège
  View) mais n'avait rien à apporter à ce chantier-là. Question ouverte pour Thomas au
  paragraphe des questions ci-dessous.

- 2026-09-22 (routine, AXE A : améliorer, **la famille des cartes claires**, une page entière
  reprise ; axe C hier, axe B le 16/09, donc pas de répétition) : T7 monté, `git pull` avant
  modif, commit 85aef61. Journée ouverte en REGARDANT le site plutôt qu'en lisant le backlog :
  5 pages capturées en CDP, desktop 1280, puis relues une à une. **Défaut trouvé à l'œil puis
  confirmé au pixel : les 3 cartes de contact.html portaient encore la BARRE OR PLEINE en tête,
  l'interdit posé le 18/08.** Le chantier du 18/08 n'avait traité que les 6 cartes de l'accueil
  (3 arguments partenaires, 3 articles de presse) ; contact.html n'avait jamais été repassé, si
  bien que le site avait deux signatures de carte blanche selon la page, dont la plus générique
  qui existe. Zoom x3 comparatif à l'appui : liseré damier marine + or à gauche, filet or plein
  à droite. Correctif : la recette du liseré (`repeating-conic-gradient`, 6 px = deux rangées de
  3 px) **quitte le bloc `<style>` d'index.html pour `assets/styles.css`**, où elle porte
  désormais les trois sélecteurs `.part-carte`, `.presse-carte`, `.contact-carte` — une
  signature partagée par deux pages ne peut pas vivre dans le style d'une seule d'entre elles
  (constat du 12/09 sur le code recopié). La règle `@media print` a suivi : le damier est un
  fond, il ne s'imprime pas, et le filet or plein de 2 px qui prend le relais couvre maintenant
  la carte de contact aussi. Mesure de famille sur les 9 cartes après coup : même largeur, même
  bordure, même liseré 6 px, même Bebas de titre ; seul écart restant, un padding de 30/26 contre
  26/24, mesuré et LAISSÉ (4 px, et les deux familles ne se voient jamais dans le même écran).
  **2e geste, trouvé en mesurant la même famille : la ligne d'action ne s'alignait pas.** Chaque
  carte étant une colonne flex isolée, la place du bouton suivait la longueur du paragraphe : à
  1280 px le bouton « Par email » tombait 34 px plus bas que les deux autres, et l'écart changeait
  à chaque largeur. C'est le contre-exemple de circuit-dijon-prenois.com noté le 19/08 (« une
  grille de cartes s'égalise sur la ligne des actions, pas sur le haut du texte »), appliqué chez
  nous. Geste : les 3 cartes partagent les mêmes rangées (titre, texte, action, note) en
  `grid-template-rows: subgrid`, au-dessus de 901 px seulement et sous `@supports`. Support
  tranché sur données et non sur souvenir, caniuse ouvert ce jour : Chrome 117, Edge 117,
  Safari 16, iOS Safari 16, Firefox 71, 93,5 % — les quatre moteurs, donc un signe que l'iPhone
  rend aussi. Résultat mesuré : boutons alignés au pixel à 950, 1024, 1280 et 1440 ; en une seule
  colonne (mobile) chaque carte redevient indépendante et rien ne bouge. La carte sans note laisse
  sa 4e rangée vide, choix assumé : un vide en pied de carte se lit, un bouton désaligné se voit.
  **3e geste, et la vraie trouvaille du jour : un défaut PRÉEXISTANT que seule la capture a
  montré.** À 1024 px, le bouton de la carte email affichait « CONTACT.TPRACING@GMAIL.C » : le
  bouton rogne (`overflow: hidden` pour son biseau) et l'adresse, un mot sans espace, ne peut pas
  se couper. Mesuré ensuite sur 11 largeurs : **tronqué de 901 à environ 1210 px de viewport,
  jusqu'à 46 px perdus**, soit l'adresse de contact de l'association fausse à lire sur tout un
  palier d'écrans ; `@thomaspaponeracing` y perdait 25 px. Correctif : `<wbr>` avant l'arobase et
  avant « racing » pour placer la coupure là où elle a un sens, plus `overflow-wrap: anywhere` en
  filet. Vérifié : `scrollWidth <= clientWidth` sur les 3 boutons à 11 largeurs, et coupures
  REGARDÉES en capture (« CONTACT.TPRACING / @GMAIL.COM », « @THOMASPAPONE / RACING »).
  **Leçon de méthode, la plus chère du jour : ce défaut avait survécu à tous les audits parce que
  le harnais de débordement excuse tout élément dont un ancêtre rogne et tient dans le viewport,
  et un bouton rognant SON PROPRE texte est exactement ce cas.** Un test de débordement mesure
  des boîtes, il ne lit pas ; seul l'œil sur la capture attrape un texte coupé à l'intérieur de sa
  boîte. D'où la sonde ajoutée au harnais : comparer `scrollWidth` à `clientWidth` sur tout
  élément qui rogne. Écarté avec motif, pour ne pas le re-proposer : donner aux cartes de contact
  le balayage or au survol des 6 cartes de l'accueil (ce serait un effet, pas de la matière, et
  contact.html est la page dont la sobriété est assumée depuis le 11/08). Audit des aplats or sur
  fond clair passé sur les 5 pages dans la foulée : hors boutons, badges et filets de survol, il
  ne reste AUCUN or en surface sur du clair. Vérifs : 12 largeurs (320-1680) sur contact +
  2 largeurs sur les 4 autres pages = 0 débordement, 0 image cassée, 0 ratio faux, 0 erreur
  console, `scrollWidth == innerWidth` partout ; liseré à 6 px mesuré sur les 9 cartes ;
  mouvement réduit et impression contrôlés (border-top de 2 px bien repris sur contact.html) ;
  rendu sans JS sans erreur.

- 2026-09-21 (routine, AXE C : veille par captures, angle neuf **LE GESTE** — ce qui se passe
  entre le survol et le clic ; dernier jour de veille le 08/09, 13 jours d'écart, quota
  hebdomadaire de veille en retard ; dernier axe B le 16/09, donc pas de répétition d'axe) :
  T7 monté, `git pull` avant modif. Détail complet (sites, méthode, mesures) dans la section
  « Idées de la veille 21/09 » du backlog ci-dessus. Résumé : 3 mécanismes de survol/clic
  REGARDÉS en 3 états réels (Chrome headless piloté en CDP, souris envoyée en vrais événements,
  pas de simulation CSS) sur mclaren.com/racing (surface → contour), redbullracing.com (aplat
  qui fonce de 9 %), astonmartinf1.com (flèche qui neutralise sa couleur et glisse dans son
  sens) ; kosmickart.com en contre-exemple (bouton parallélogramme italique = gabarit racing
  générique) ; patek.com et aimeleondore.com bloqués par une passerelle région/cookies avant le
  contenu réel. **IMPLÉMENTÉ le jour même** : la flèche ↗ de `.presse-carte .lire` et
  `.lire-duo` (section « Ils parlent de nous », accueil, hors de la zone Instagram interdite à
  cette routine) glisse de 3 px en diagonale au survol de sa carte ou d'elle-même — reprise du
  mécanisme Aston Martin, `transition: transform .2s ease`, geste du lecteur donc pas de garde
  reduced-motion (même logique que le lift de carte déjà en place). **Écarté avec motif** : le
  mécanisme McLaren (surface pleine → contour au survol) sur `nav .nav-cta` — c'est le seul
  bouton du site où un aplat or plein est un choix permanent assumé (règle du 18/08), le vider
  au survol lui retirerait ce qui le distingue des autres liens. Vérifs : 5 pages x 2 largeurs
  (1280/375) via CDP, 0 débordement, 0 erreur console (Runtime.exceptionThrown + Log niveau
  error surveillés) sur les 5 pages ; hover/pressé capturés et comparés au pixel (delta RGB
  mesuré chez Red Bull, bbox de diff chez McLaren et Aston Martin) avant d'écrire une ligne de
  DA. DA-TPRACING.md enrichi d'une entrée datée. Seul index.html a changé ; les fichiers non
  validés déjà présents dans l'arbre (`collage-origines.webp`, logos WebP) n'ont pas été
  touchés, laissés en attente de Thomas comme les jours précédents.

- 2026-09-21 (routine feed Insta, `maj-feed-insta-site`) : **encore aucune lecture possible, blocage
  inchangé depuis le 24/08.** Les outils du Chrome connecté répondent « not connected » (deux tentatives),
  et `ps -Ao command` confirme qu'**aucun processus Google Chrome ne tourne sur la machine**, headless ou
  non (contrairement au 01/09, pas de reliquat headless cette fois). T7 monté, dépôt à jour après
  `git pull` (rien à faire côté écriture, le blocage est uniquement la lecture d'Instagram). La grille de
  `pilote.html` reste figée sur les 3 posts posés le 25/07 (DbDIlw9DNT-, Da0czcVDLSv, DavPpbfjFkZ). Aucun
  fichier du feed touché, seule cette ligne est commitée ; les modifications non validées déjà présentes
  dans le dépôt (`collage-origines.webp` et les logos WebP de la routine design) n'ont pas été touchées
  non plus.
  ❓ EN ATTENTE DE THOMAS, inchangé depuis le 24/08 (deux options posées, aucune tranchée) : la routine a
  besoin que **Chrome soit ouvert avec le volet Claude connecté (Profil 2)** au moment du déclenchement.
  Soit ouvrir Chrome avant l'heure de la routine, soit m'autoriser à le lancer moi-même en début de run.

- 2026-09-16 (routine, AXE B : audit, dimension **PERF**, pas auditée en profondeur depuis le 08/08 —
  5 semaines ; 13/09 était un jour A, 12/09 un jour B, 08/09 un jour C, donc les deux quotas
  hebdomadaires étaient déjà tenus la semaine passée, mais aucun run n'a eu lieu les 14 et 15/09,
  et le poids réel des pages restait le point le plus ancien de la rotation) : **rien à corriger,
  le site reste sain**, mais le rig de mesure a montré une nouvelle faille avant d'y arriver. T7 non
  monté → clone `--depth 20` dans le scratchpad. Détail complet des constats et de la méthode dans
  la section « Constats de l'audit PERF du 16/09 » ci-dessus (chemin critique 1280 px ≈ 22,3 Ko HTML
  gzip + 14,1 Ko CSS gzip + 3 polices déjà compressées, poids scrollé de l'accueil ≈ 940 Ko hors
  vidéo, vidéo galerie toujours différée à 5,4 Mo pour les 2 variantes, tous les ratios d'image hors
  `object-fit:cover` ≤ 2,4× la cible DPR2, gzip actif en prod, aucun fichier orphelin). **Piège de
  rig neuf, à retenir pour toutes les prochaines mesures de poids dans ce pane : la Resource Timing
  API (`transferSize`/`encodedBodySize`) renvoie des valeurs fausses (300 fixe, ou 0) même dans une
  iframe same-origin correctement dimensionnée — un `fetch()` direct sur le même fichier donne le
  bon `content-length`, donc peser une page exige de reconstruire la sélection du navigateur
  (AVIF/srcset/sizes/DPR2/`<source media>`) en dehors du navigateur plutôt que de lire ses
  compteurs.** Vérifs : 5 pages à 1280 et 390, curl d'en-têtes sur `index.html` et `styles.css` en
  prod. Rien poussé (aucune ligne de code changée), seul ce Journal + la section de constats sont
  commités, conformément à la règle « pas de changement gratuit ».
- 2026-09-13 (routine, AXE A : design ; 12/09 était un jour B, 09/09 un jour A, 08/09 un jour C, donc
  les deux quotas hebdomadaires d'audit et de veille étaient déjà tenus) : **la section la plus
  stratégique du site était la seule dont le titre n'était pas aligné comme les autres.**
  T7 monté, `git pull` passé avant toute modification.
  **(1) Le défaut, trouvé par la mesure et pas par l'impression.** En balayant l'alignement de tous les
  h2 des pages (script sur `main h2`, `textAlign` calculé plus rect), l'accueil sort net : sept titres
  de section sur huit posés à x=76, un seul centré, « Ils nous font confiance ». Les deux autres blocs
  centrés du site ne sont pas des sections mais des bandeaux d'appel (« Envie d'écrire la suite avec
  nous ? », « La suite s'écrit maintenant »), donc un objet différent qui a le droit d'être centré.
  L'écart se voyait aussi en mobile 390, où tout le reste de la page est fer à gauche. Autrement dit
  la seule section qui parle aux partenaires était celle qui ne parlait pas la langue du site.
  **(2) Le geste, et les variantes REGARDÉES avant de trancher.** Trois maquettes montées par injection
  CSS dans la page servie en local, capturées en x2 et relues (`shots/mq-*.png` du scratchpad) : titre
  à gauche avec filet pleine largeur dessous ; filet marine pâle en fin de ligne de titre ; filet or en
  fin de ligne. Le filet marine à 22 % disparaît sur le blanc cassé : il ne tient pas le vide, il le
  laisse. Le filet or de 2 px, lui, termine la ligne et reste un TRAIT, jamais une surface (règle du
  18/08). Retenu, avec sa mécanique : `.trust-ligne` en flex, le h2 en `flex: 0 1 auto` et le filet en
  `flex: 1 1 196px`, 196 px étant la largeur MESURÉE d'une tuile de la bande qu'il annonce. En dessous
  de cette place le filet passe tout seul sous le titre, sur toute la largeur, ce qui donne la première
  maquette : deux compositions justes, une seule règle, et **aucun point de rupture inventé** (bascule
  mesurée entre 1150 et 1100 px, et le titre ne passe à deux lignes qu'à 640).
  Réglage attrapé à la mesure : dans un conteneur flex la marge basse du h2 ne fusionne plus avec la
  marge haute du lead, l'en-tête s'allongeait de 22 px sans que rien ne le demande. Marge portée par le
  conteneur, écarts revenus à 22 px partout.
  **(3) Ce que la modification a révélé en cascade.** En mouvement réduit et sans JavaScript, la bande
  devient un mur statique de 18 logos, et ce mur était `justify-content: center` : il démarrait 35 px à
  DROITE du titre et laissait un trou de part et d'autre de sa dernière rangée de trois. Tant que le
  titre était centré, ça se tenait ; avec un titre à gauche, c'était un désalignement franc. Mur passé
  en `flex-start` dans les trois contextes concernés (mouvement réduit, sans JS, impression) : tuiles à
  x=76 comme le titre, dernière rangée alignée à gauche. C'est aussi la grille à trous relevée le 10/08
  chez m-sport.co.uk comme contre-exemple, corrigée chez nous.
  **(4) Écartés en connaissance de cause.** Un compte de partenaires en fin de ligne de titre (façon
  « 18 PARTENAIRES ») : la bande mêle les actifs 2026 et d'anciens soutiens, le chiffre serait vrai pour
  les logos et faux pour la phrase (voir la question posée plus bas). Le rail de position de la veille
  du 10/08 (baltic-watches.com) : un indicateur de position sur un ruban qui boucle indique une position
  qui n'existe pas. Le liseré damier en guise de filet : il est déjà la signature des six cartes posées
  juste au-dessus, à moins d'un écran, et se serait redoublé.
  **(5) Vérifications.** 5 pages x 8 à 13 largeurs de 320 à 1680 : `scrollWidth == innerWidth` partout,
  0 image cassée, 0 ratio d'image faux, 0 erreur console, 0 exception. Les seuls « débordements »
  rapportés par le harnais sont les faux positifs déjà connus (le bandeau incliné, les mots géants
  outline, les emblèmes de fond : décors volontairement plus larges que la page, rognés par `html` et
  `body`). En plus du nominal, les quatre états de la section ont été mesurés ET regardés : mouvement
  réduit, sans JavaScript, impression (le filet y est masqué comme celui de `.signature-charte`, mur
  aligné), et le rendu au pixel de la jonction titre-filet en zoom x2. Prod : build `built` et marqueur
  de contenu comparé entre le dépôt et la page en ligne.
  **(6) QUESTION POUR THOMAS, rien n'a été publié dessus.** La bande porte 18 logos, dans l'ordre
  « actifs 2026 puis anciens soutiens », mais rien à l'écran ne dit où passe la frontière. Deux options,
  aucune prise sans toi : (a) on l'écrit (« Partenaires 2026 » puis « Ils nous ont soutenus »), ce qui
  suppose que tu valides la liste exacte de chaque groupe ; (b) on n'écrit rien et la bande reste un mur
  de soutiens sans date, ce qui est la situation actuelle et reste parfaitement défendable.
  Rappel groupé des deux autres questions toujours ouvertes : le profil Facebook `thomas.pne.9` reste
  en cul-de-sac pour tout visiteur non connecté (7 liens sur le site, question du 06/09), et le feed
  Instagram de pilote.html est figé depuis le 25/07 faute de Chrome ouvert au passage de la routine
  (question du 01/09, six échecs).

- 2026-09-12 (routine, AXE B : audit, dimension **CONSOLE ET JS**, la seule de la rotation jamais
  auditée en propre ; 08/09 était un jour C, 09/09 un jour A, aucun run les 10 et 11) : **le bandeau
  défilant démarrait tout seul et rien ne pouvait l'arrêter sur un téléphone, exactement le défaut
  corrigé le 06/09 sur la bande partenaires, laissé sur les deux pages principales.**
  T7 non monté, journée faite depuis un clone du dépôt dans le scratchpad, poussée de là.
  **(1) Ce que le parcours nominal donne : rien.** 5 pages x 2 largeurs (1280 et 390 tactile), chargement,
  scroll complet par paliers, puis un aller-retour de redimensionnement pour éprouver les gestionnaires
  `resize` : **0 exception, 0 message de console, 0 requête en échec, 0 réponse ≥ 400**. C'était attendu,
  les vérifications quotidiennes contrôlent déjà « 0 erreur console » ; c'est justement pourquoi cette
  dimension ne se juge pas là.
  **(2) Les surfaces interactives, jamais exercées par une vérification jusqu'ici, tiennent.** Lightbox :
  ouverture au clic, verrou de défilement posé (`overflow: hidden`) et rendu, focus porté sur le bouton
  Fermer, trois flèches droite (compteur 01/06 → 04/06, image pleine taille décodée à 1400 px), cycle de
  Tab correct sur les trois boutons dans l'ordre du DOM, Échap qui rend le focus à la vignette d'origine
  et restitue la position de lecture au pixel (scrollY 4852), puis réouverture immédiate et fermeture par
  le fond. Bande partenaires : le bouton du 06/09 bascule bien `running → paused → running`, **en 1280 ET
  en 390 tactile**. Carrousels Insta : les 4 diapositives sont construites au premier survol et RÉUTILISÉES
  au second (4, pas 8), nettoyées à la sortie. Aucune erreur sur aucune de ces séquences.
  **(3) Une fausse piste, mesurée puis écartée.** Le parallax de `.bande-origines` programme un
  `requestAnimationFrame` à CHAQUE événement de scroll, sans verrou, et chacun fait un
  `getBoundingClientRect` suivi d'une écriture de style : sur le papier, empilement et travail de mise en
  page en rafale. Instrumenté (`requestAnimationFrame` et `getBoundingClientRect` enveloppés, compteurs)
  sur un scroll réaliste de 120 pas : 52 événements, 246 rAF, **5 rAF en attente au maximum** et
  5 mesures de rect. Chrome ne livre qu'un événement de scroll par frame, l'empilement est borné. Aucun
  correctif : la suspicion venait de la lecture du code, la mesure l'a démentie.
  **(4) Le défaut, et l'angle qui l'a fait apparaître.** Il est sorti du test SANS JavaScript, le seul
  qui demande ce qui tourne tout seul : script désactivé, `.marquee .piste` gardait
  `animation: defile 30s linear infinite`, alors que la bande partenaires, elle, avait été mise en mur
  statique le 06/09 « pour qu'il n'y ait jamais de mouvement sans commande ». En remontant le fil, le
  défaut était plus large que le cas sans JS. Avec JavaScript, le bandeau porte une dérive constante de
  **0,65 px par frame, soit 39 px/s mesurés sur pilote.html**, qui démarre seule et ne s'arrête jamais.
  Son unique frein est `.marquee:hover` doublé d'un `mouseenter` : mesuré dans un Chrome émulé tactile à
  390 px, `hover: false` et `pointer: coarse` sont vrais, donc **ce frein n'existe pas sur un téléphone**.
  Mouvement automatique, sans commande, sur les deux pages les plus lues du site : critère WCAG 2.2.2,
  niveau A, et la règle maison du 06/09 prise une seconde fois en défaut au même endroit.
  **(5) Une première réponse, écartée à la capture.** Reprise de la recette validée le 06/09 : carré
  biseauté 34 px, marine, glyphe or 13 px, liseré or, posé au bout de la bande et couché dans sa pente.
  Implémenté, capturé, regardé en zoom x3 : dans une bande de 50 px de haut il touche les deux filets or,
  la piste lui passe contre (« FEED RACING FRANCE » et une pastille damier collées à son arête, la
  pastille dépassant sur sa droite) et il lit comme un widget rapporté sur une bande de signature. C'est
  l'interdit « plaque collée » vu dans notre propre travail. Retiré entièrement.
  **(6) Le geste retenu : enlever le moteur au lieu d'ajouter un bouton.** Le commentaire du code
  promettait déjà « asservi à la vitesse de scroll, façon vitesse réelle » — la dérive constante était
  précisément ce qui démentait cette promesse. Elle est supprimée : le bandeau ne bouge plus que de ce
  que le lecteur bouge (`x -= vel * 0.5`, la bande parcourt la moitié du chemin du lecteur). Plus de
  mouvement automatique, donc **plus rien à commander** : aucun mobilier ajouté, aucun pixel de la bande
  changé, et la promesse du code devient vraie. Vérifié sur capture en 1280 et en 390 : la bande est
  identique à celle d'hier.
  **(7) Le nettoyage que ce geste a rendu possible.** `@keyframes defile`, la déclaration
  `animation: defile 30s linear infinite`, la règle `.marquee:hover .piste { animation-play-state: paused }`
  et la ligne `.marquee .piste { animation: none }` du bloc mouvement réduit n'existaient plus que pour
  s'annuler les unes les autres. Plutôt que d'ajouter une quatrième annulation (`html:not(.js)`, qui avait
  été écrite puis jugée de trop), la source est supprimée : le bandeau n'a plus aucune animation CSS, dans
  aucun chemin, par construction. Ajouté aussi un plancher sur la vélocité et le cisaillement (< 0,02 et
  < 0,01 → 0) : au repos, la boucle n'écrit plus rien du tout, **0 écriture de style mesurée sur 3 s**,
  contre une par frame auparavant.
  **(8) Vérifications.** Les trois chemins, sur les deux pages : nominal, mouvement réduit émulé, et
  script désactivé → `animationName: none` partout, et **0 px/s au repos** dans les trois. Sous scroll, la
  bande répond (101 à 136 px pour 400 px de scroll, en headless bridé). Au repos, après stabilisation :
  0 px de déplacement et **0 écriture de style en 3 s**, sur les 4 combinaisons page x largeur. Puis
  5 pages x 12 largeurs (320, 375, 390, 414, 600, 601, 768, 820, 1024, 1280, 1440, 1680) = **60 mesures** :
  0 erreur JS, 0 ratio d'image faux, 0 image cassée, `scrollWidth == innerWidth` partout, et
  `animationName: none` sur les 60. Les 18 à 36 débordements relevés par largeur ont tous été remontés
  jusqu'à leur chaîne d'ancêtres : `.marquee` et ses `<span>`/`<i>` (la bande pleine cadre, rognée par son
  propre `overflow: hidden`), les `<svg><use>` du grain, et `.mot-geant` — tous voulus, aucun ne crée de
  défilement horizontal. La seule « image sans source » signalée est le `<img class="lb-img">` de la
  lightbox, volontairement sans attribut `src` depuis le 06/09. Enfin le jeu de tests d'interactions
  repassé après modification : lightbox, bouton partenaires et carrousels inchangés.
  **(9) Poids.** +126 octets de CSS, +548 octets par page touchée, uniquement des commentaires expliquant
  le pourquoi. La CSS perd deux règles et un `@keyframes`.
  **(10) Ce qui est versé au backlog** (section « Constats de l'audit CONSOLE ET JS du 12/09 ») : cinq
  constats non corrigés aujourd'hui, dont le principal est un ordre de fragilité — sur index.html, onze
  fonctionnalités vivent dans UN seul bloc `<script>`, et les deux déréférencements non gardés du fichier
  (`navbar` et `t3.closest('.hero')`) sont placés en amont de la commande d'accessibilité de la bande
  partenaires et de TOUTE la lightbox.
  **(11) Écart d'intendance relevé.** Le run du 09/09 a poussé le commit 8b39479 (marqueur de page en
  damier dans la nav, plateau de barre opaque) **sans écrire sa ligne de Journal** : le travail est en
  ligne, sa trace manquait. Elle est rétablie ci-dessous à partir du message de commit, signalée comme
  reconstruite.
  **(12) Rig, leçons du jour.** (a) Le protocole DevTools finit par ne plus répondre du tout quand les
  cibles s'accumulent : après 60 chargements de page, `/json/list` lui-même expire et tout run suivant
  meurt sur `no close frame received` — tuer et relancer Chrome entre deux campagnes, ne pas se fier au
  seul `close_target`. (b) Un test de vitesse de bande mesuré en headless est FAUX tant qu'on n'a pas
  laissé la vélocité retomber : le rAF y tourne à ~20 fps au lieu de 60, la décroissance exponentielle
  prend donc trois fois plus longtemps et une fenêtre de 2,5 s attrape une traînée qu'on lit comme une
  dérive résiduelle. La preuve propre n'est pas une vitesse, c'est un **compteur d'écritures de style**
  posé en `MutationObserver` sur l'attribut `style` : 0 écriture, aucune interprétation possible.

- 2026-09-09 (routine, AXE A : design ; **ligne rétablie le 12/09**, reconstruite depuis le message du
  commit 8b39479 — le run du jour avait poussé son travail sans écrire au Journal). Le marqueur de page
  et le survol produisaient le même trait or plein : sur pilote.html, survoler « Contact » marquait ce
  lien exactement comme la page courante. L'état actif prend le liseré damier des cartes (recette dictée
  par le fond : or sur transparent, puis marine + or sur le plateau clair), calé à 6 px d'air sous les
  capitales, et le filet or redevient le geste du survol seul. Le plateau de la barre passe opaque et
  perd son `backdrop-filter` : mesuré au pixel, le flou ne changeait rien au-dessus d'une photo (10/255)
  et ne servait qu'à effacer la trame qui traversait les 5 % de transparence ; sans lui la barre est plus
  propre et le fantôme du mot géant a disparu. (Cela tranche le point (b) laissé ouvert par la veille du
  08/09 sur le `blur(9px)`.) Vérifications du jour non consignées : à considérer comme faites en ligne,
  le travail y est.

- 2026-09-08 (routine, AXE C : veille par captures, angle neuf **L'EN-TÊTE** ; dernier jour de veille le
  04/09, 06/09 en axe A puis B, aucun run le 05 ni le 07) : **la veille a trouvé une section du site que
  rien ne liait plus, sur tout téléphone et toute tablette.** T7 monté, `git pull` passé avant toute
  modification (la modif locale du collage origines est laissée non commitée, elle attend toujours Thomas).
  **(1) Ce qui a été regardé.** Six sites capturés au protocole DevTools, haut de page + section de contenu
  + descente profonde, en desktop 1280 ET en mobile 390, menu mobile ouvert par script quand il existe :
  caterhamcars.com, kartcrg.com, birelart.com, oscarpiastri.com, sauber-group.com (Audi Revolut F1),
  studiofreight.com, plus la liste Awwwards du jour. Chaque capture relue avant d'écrire, le code seulement
  ensuite. Angle choisi parce que les veilles ont regardé les heros et les cartes (16/08), la matière
  photographique (19/08) et la clôture de page (04/09), jamais la barre du haut, qui est pourtant le seul
  bloc que le visiteur revoit sur les cinq pages.
  **(2) Le défaut, et comment la veille l'a fait apparaître.** Les six sites cachent des liens, aucun ne les
  supprime : Caterham verse ses huit liens dans un panneau noir plein écran sous 1 200 px, Birel ART et CRG
  font pareil, Piastri n'a que deux choses à porter. En revenant sur TPRacing, la règle `nav ul
  li.masque-mobile { display: none }` vivait dans le palier `max-width: 820px` et faisait **disparaître
  purement et simplement « L'association » et « La trajectoire »**, sans panneau pour les recevoir puisque
  le site n'en a pas. Deux conséquences mesurées. D'abord la coupe tombait 220 px trop tôt : à l'échelle
  typographique de ce palier, les cinq liens occupent **447 px fixes**, et avec le logo et le padding de 4 %
  le `gap` flex déclaré (20 px) tient encore à **600 px** (26 px mesurés) pour ne casser qu'à 580 (report de
  13 px). Autrement dit à 819 px la barre gardait **227 px de vide** entre le logo et les liens tout en en
  supprimant deux. Ensuite, et c'est le vrai défaut : `#trajectoire` n'était cité QUE par ce lien de nav,
  vérifié sur les cinq pages (`grep` : cinq occurrences, toutes dans la nav, zéro dans les pieds), donc sur
  tout écran de moins de 821 px, **la section « La trajectoire » n'avait plus un seul lien entrant nulle part
  sur le site.**
  **(3) Le correctif, deux gestes.** (a) Le repli passe dans son propre palier `@media (max-width: 600px)`,
  la largeur MESURÉE où la barre cesse de tenir, pas une valeur ronde : les cinq destinations reviennent sur
  toute la bande 601-820, qui couvre l'iPad portrait (768), les tablettes et les téléphones en paysage.
  (b) Sous 600 px, où les deux ancres ne tiennent réellement plus, « La trajectoire » entre dans la rangée
  `.foot-liens` des quatre pages qui portent déjà « L'association » (pilote, contact, mentions légales, 404),
  juste après elle, dans l'ordre de la nav. Le pied d'accueil n'est pas touché : la section y est sur la page
  qu'on lit déjà. Une déclaration CSS et quatre lignes de HTML, aucun composant nouveau.
  **(4) Les fausses pistes, écartées avant de coder.** Ajouter un burger et un panneau plein écran comme
  Caterham : c'est le geste que six sites sur six emploient, mais il crée un composant entier pour porter
  DEUX liens, et la leçon du 25/07 (« ça en fait trop ») vaut ici. Reculer la coupe à 640 px « pour avoir de
  l'air » : ç'aurait été une valeur à l'œil, alors que le site déclare lui-même son minimum, le `gap: 20px`
  de la barre. Et masquer autrement en mobile : le problème n'était pas l'affichage, c'était l'absence de
  destination de repli.
  **(5) Ce que la veille a versé au backlog** (section « Idées de la veille 08/09 ») : 1 idée retenue et
  faite, 2 retenues et bloquées (le marqueur d'onglet actif et l'étiquette de rubrique comme un seul objet,
  vu chez CRG en bloc rouge plein ; la barre qui ne change jamais d'état, vue chez Caterham, qui pose la
  question de notre `backdrop-filter: blur(9px)` sous un plateau opaque à 95 %, soit un flou qui n'a presque
  rien à flouter), 4 écartées motivées (toute la nav derrière un burger en desktop, la barre qui disparaît au
  scroll, le burger à gauche avec logo centré, la couleur de marque en aplat plein sur le bouton de menu).
  **(6) Vérifications.** 5 pages x 12 largeurs (320, 375, 390, 414, 600, 601, 620, 768, 820, 1024, 1280,
  1680) = **60 mesures** : bascule nette 3 liens à 600 / 5 liens à 601 sur les cinq pages, 0 image cassée,
  0 ratio d'image faux, `scrollWidth == innerWidth` partout, 0 erreur console sur les 5 pages en 390 et 1280.
  Seul dépassement relevé : le mot géant en contour, qui est un débordement VOULU (24 relevés, tous
  `.mot-geant`, aucun scroll horizontal créé). Le harnais du jour est plus permissif que celui des jours
  précédents, il le signale au lieu de le taire. Captures avant/après de la barre à 768 et 820 regardées, et
  pieds relus à 320, 390 et 1280 (la rangée se replie proprement sur deux lignes, elle ne déborde pas).
  Puis prod : build Pages `built` sur c798ed5, **shasum identique dépôt/prod sur styles.css et les 4 pages
  modifiées**, et la bascule retestée EN LIGNE à 768, 820, 600 et 390.
  **(7) Rig, les leçons du jour.** `PUT /json/new` : Chrome 152 refuse désormais le `POST` sur cet endpoint
  (405 Method Not Allowed), tout le harnais de capture sortait en échec sans autre message. Le test de
  débordement ne peut PAS se contenter de « a un ancêtre qui rogne » : `html` et `body` portent
  `overflow-x: hidden/clip` sur ce site, donc la remontée naïve exclut la page entière et le harnais rapporte
  triomphalement zéro défaut. Il faut s'arrêter avant `body` et exiger que l'ancêtre rogneur tienne
  lui-même dans le viewport. Une image `naturalWidth === 0` n'est pas cassée si elle est en `loading="lazy"`
  sous la ligne de flottaison : filtrer sur l'intersection avec le viewport, sinon chaque page ressort avec
  trois « images cassées » imaginaires. Enfin `studiofreight.com` et `jota.sport` ignorent `window.scrollTo`
  (défilement piloté en JS) : les trois captures sortent identiques, et `jota.gp` n'existe pas du tout.

- 2026-09-06 (routine, 2e passage du jour, AXE B : audit, dimension ACCESSIBILITÉ ; le passage du
  matin était un jour A, le 04/09 un jour C, et le dernier jour B remontait au 24/08) :
  **la bande partenaires ne pouvait pas être arrêtée sur un téléphone.**
  T7 non monté, journée faite depuis un clone `--depth 3` dans le scratchpad.
  **(1) Le défaut, et comment il a été trouvé.** L'audit de structure (5 pages x 2 largeurs, titres,
  repères, noms accessibles, aria, ids, cibles tactiles, médias, formulaires) ressort propre : aucun
  `alt` manquant, aucun élément interactif sans nom, aucun saut de niveau de titre, aucun `tabindex`
  positif, aucun id dupliqué, aucun `aria-labelledby` non résolu, `main` unique sur les 5 pages. La
  seule anomalie est venue de l'inventaire de ce qui BOUGE en boucle : la bande des 13 logos
  partenaires tourne en `animation: defile-partenaires 58s linear infinite`, et ses deux seules
  commandes d'arrêt sont `.trust-band:hover` et `.trust-band:focus-within`. Mesuré dans un Chrome
  émulé en tactile à 390 px : `pointer: coarse` et `hover: none` sont vrais, donc la règle `:hover`
  ne peut jamais s'appliquer, et le `:focus-within` demande de poser le focus sur une tuile, ce qui
  sur un téléphone veut dire ouvrir le site du partenaire. Sur mobile, la bande défile donc à
  **71,2 px/s sans aucun moyen de l'arrêter** (131,6 px/s en 1280), et chaque logo est un lien de
  150 px de large qui traverse l'écran en moins de cinq secondes : une cible mouvante.
  C'est le critère WCAG 2.2.2 (niveau A) et c'est surtout la règle maison du 16/08 prise dans l'autre
  sens : le survol ne porte pas seul un fait, et il ne porte pas seul une COMMANDE non plus.
  **(2) Le correctif.** Un bouton de défilement posé sous la bande, aligné à son bord droit, à 16 px
  d'elle (le `gap` de la bande elle-même, pas un intervalle inventé). Carré biseauté maison de 38 px,
  fond marine, glyphe or de 13 px, les deux coins coupés haut-droit et bas-gauche de tous les biseaux
  du site, anneau de focus `inset` puisque le `clip-path` rogne outline et ombre. Il bascule une
  classe `.fige` sur la bande, et son nom accessible dit l'action à venir (« Mettre en pause le
  défilement des partenaires » / « Reprendre le défilement des partenaires »). Trois garde-fous :
  en mouvement réduit la bande est déjà un mur statique, donc la commande n'existe pas ; le bouton
  est posé PAR LE SCRIPT, et une règle `html:not(.js)` met la bande en mur statique quand le script
  ne tourne pas, pour qu'il n'y ait jamais de mouvement sans commande ; et `@media print` la retire.
  **(3) Le reste de l'audit, sain et vérifié.** Visibilité du focus mesurée AU PIXEL et non dans le
  code : on tabule pour de vrai, on capture la zone de l'élément avec et sans focus, on compte les
  pixels qui changent. Les 5 pages passent, du lien d'évitement aux cartes de presse, avec un
  minimum de 348 pixels changés sur le plus petit élément (le nouveau bouton) et 12 987 sur une carte
  de presse. Lightbox revérifiée : `role=dialog`, `aria-modal`, piège à focus dans l'ordre du DOM,
  Échap, focus rendu à la vignette. Cibles tactiles : les seuls éléments sous 24 px sont des liens
  DANS une phrase, cas explicitement exempté par WCAG 2.5.8.
  Contraste MESURÉ AU PIXEL sur les captures rendues (jamais par remontée du DOM, leçon du 19/08) :
  396 mesures sur 5 pages x 2 largeurs, **aucun échec réel**. Les deux seules alertes sur le fond
  dominant sont le même artefact de méthode, et il vaut la peine d'être écrit : le nœud de texte
  « se » de l'accroche du hero a pour boîte le `span.hl` qui contient AUSSI le mot doré
  « transmet », donc la couleur dominante trouvée dans ce rectangle est l'or du mot voisin, pas un
  fond. Vérifié en REGARDANT le hero : blanc cassé et or, tous deux posés sur la photo sombre.
  **Règle de rig qui en sort : la boîte d'un nœud de texte n'est pas son fond dès qu'un frère porte
  une autre couleur.**
  **(3 bis) Un second défaut, trouvé par le harnais de vérification et corrigé le même jour.** Il
  signalait `index.html` comme image cassée sur l'accueil à toutes les largeurs : l'image de la
  lightbox était créée avec `src=""`, et une source VIDE n'est pas une source absente, elle se résout
  sur l'URL du document. L'accueil demandait donc sa propre page une seconde fois à chaque visite.
  Attribut retiré, la source étant de toute façon posée par le script à l'ouverture ; plus aucune
  entrée `index.html` dans `performance.getEntriesByType('resource')`, et lightbox rouverte pour
  contrôle (bonne image, focus au bouton Fermer, Échap qui rend le focus à la vignette).
  **(4) Fausses pistes écartées, et trois pièges de harnais neufs.** (a) Les cibles sous 24 px sont
  toutes des liens dans une phrase, exemptés par WCAG 2.5.8, rien à corriger. (b) L'idée de figer la
  bande sous un point de rupture mobile a été écartée : le défaut n'est pas la largeur, c'est
  l'absence de commande, et un mur statique sur téléphone aurait supprimé le mouvement voulu par
  Thomas au lieu de le rendre commandable. (c) Les 60 `target="_blank"` sans mention de nouvel
  onglet sont notés au backlog, pas corrigés : le point est advisory et alourdirait 60 intitulés.
  **Pièges de harnais, coûteux, à retenir.** (i) En Chrome headless piloté en CDP,
  `document.hasFocus()` vaut **false** et NI `:focus` NI `:focus-visible` ne matchent : tout audit de
  focus sort « aucun anneau » partout. Remède : `Emulation.setFocusEmulationEnabled` avec
  `enabled: true`, une ligne, et les anneaux réapparaissent. (ii) Le neutraliseur de reveals
  `*{opacity:1;visibility:visible}` **rouvre le voile d'intro `#intro` et la lightbox**, qui sont
  masqués exactement par ces deux propriétés : toutes les captures de l'accueil sortaient sous un
  voile sombre plein écran, et l'audit de contraste comme celui du focus donnaient des chiffres
  faux sans rien signaler. Le neutraliseur s'écrit désormais
  `:not(svg):not(svg *):not(.lightbox):not(.lightbox *):not(#intro):not(#intro *)`. C'est la même
  famille que la leçon du 04/09 sur les SVG et que celle du 16/08 sur les méga-menus : **le
  neutraliseur ne neutralise pas, il RÉVÈLE, et ce qu'il révèle se pose par-dessus la mesure.**
  (iii) `scroll-behavior: smooth` du site s'applique aussi à `scrollIntoView` et `scrollTo` du
  harnais : le rect est lu à un endroit et la capture prise à un autre. Poser
  `documentElement.style.scrollBehavior = 'auto'` avant toute mesure, et attendre que `scrollY` soit
  stable sur deux lectures.
  **Vérifs.** 5 pages x 6 largeurs (320 à 1680) = 30 mesures : 0 débordement, 0 texte hors boîte,
  0 ratio d'image faux, 0 image cassée, 0 erreur console. Bouton regardé en 1280 et en 390, dans ses
  deux états, avec zoom x4 sur le biseau. Mouvement réduit : mur statique de 18 logos, aucune
  commande affichée. Script coupé (`Emulation.setScriptExecutionDisabled`) : pas de classe `js`,
  `animation: none`, un seul lot de logos, aucune commande, donc aucun mouvement sans commande.

- 2026-09-06 (routine, AXE A : design, 04/09 était un jour C, 24/08 un jour B, aucun run abouti entre les
  deux) : **l'arête diagonale porte enfin le damier.** Le chantier avait été ouvert le 01/09 sur le T7
  (règle `.diag-haut::before` écrite dans styles.css, jamais vérifiée, jamais commitée, aucune ligne de
  Journal : ce run s'est arrêté avant la fin), retrouvé ce matin sous forme de modification locale qui
  bloquait le `git merge` avec l'origine. Mise de côté (stash), dépôt remis à jour sur 638e4ab, puis
  reprise et jugée SUR CAPTURES avant toute décision.
  **(1) L'idée, et pourquoi elle passe le test DA.** Item de la veille du 19/08 (vu chez Spa : la
  diagonale qui sépare la photo du texte est faite de trois filets inclinés, pas d'un bord net). Chez
  nous, le site ferme déjà ses deux heros par une bande damier pleine largeur, mais les trois bascules
  diagonales (accueil : trajectoire et galerie, pilote : appel final) restaient des pentes nues. Les
  quatre questions : (1) le drapeau à damier, c'est la course ; (2) deux mots du vocabulaire maison
  mariés, le damier et la coupe à 2.3vw, aucun langage importé ; (3) 10 px d'or sur le marine de la
  section, l'accent reste un filet ; (4) de la matière sur une arête qui était muette, pas un effet.
  **(2) Le mécanisme.** `.diag-haut::before` : bande de 20 px centrée sur la ligne de coupe (y = 1.15vw
  au milieu de la section), tournée de -1,3175 deg (atan(2.3/100)), damier `repeating-conic-gradient`
  or sur transparent, tuile 10 px donc cellule 5 px, opacité .85, z-index 2. La bande dépasse de 10 px
  AU-DESSUS de la coupe, soit exactement une période du damier, et le `clip-path` du parent recoupe ce
  dépassement : l'arête visible EST la coupe, et un écart de sous-pixel entre les deux pentes est
  absorbé au lieu de faire un filet clair. Sur le papier, `*::before { background-image: none }` de la
  feuille d'impression la retire avec le reste du décor. Aucun HTML touché, aucun octet d'image ajouté.
  **(3) Vérifié en regardant, puis au pixel.** Chrome headless piloté en DevTools (port 9333) sur le
  serveur local : les 3 arêtes en 1280 et 390, zooms gauche, centre et droite de chacune, puis 7 largeurs
  (320, 390, 560, 768, 1024, 1280, 1680) sur les deux bascules clair vers marine (galerie, appel pilote)
  avec lecture colonne par colonne de la capture : la bande est flush sur la coupe à 1 px près, épaisseur
  mesurée 10 à 11 px (anticrénelage), et la moitié des colonnes touchent une cellule or en tête de bande,
  ce qui est la définition même d'un damier. `scrollWidth` égal à la largeur d'écran sur les 7 largeurs,
  0 erreur console, les seuls rects hors écran sont les mots géants de décor, hors écran par conception.
  L'arête de la trajectoire pose sur la bande origines (photo) : jugée à l'œil sur les zooms, la mesure
  par « premier pixel non clair » n'y a pas de sens.
  **(4) Prod.** Push 04bbd29, build `built` sur ce commit, shasum de styles.css identique dépôt/prod
  dix secondes après le push, styles calculés relus EN LIGNE (hauteur 20 px, rotation, tuile 10 px).
  Détail consigné sans le traiter : les deux bandes de hero n'ont pas la même épaisseur (accueil 12 px,
  pilote 10 px). L'arête prend 10 px, celle du pilote, et reste un filet subordonné aux bandes pleines.
  Pas d'unification aujourd'hui, l'écart n'est pas visible d'une page à l'autre et le chantier du jour
  est l'arête. Fausse piste corrigée : le commentaire CSS du 01/09 annonçait « même géométrie que le
  hero », il dit maintenant « même recette » et note l'écart 12/10.
  Rig : `Page.captureScreenshot` avec `clip` a renvoyé une zone blanche hors sujet (le repère du clip
  n'est pas celui du viewport après scroll), capturer le viewport entier et recadrer en PIL. Chrome
  headless tué en fin de run, serveur local aussi. Le collage-origines.webp et les .webp de logos non
  suivis du T7 n'ont pas été touchés, toujours en attente de Thomas.

- 2026-09-04 (routine, AXE C : veille par captures, angle neuf **la CLÔTURE d'une page** ; dernier jour
  de veille le 19/08, dernier run de la routine le 24/08 en axe B, aucun run du 25/08 au 03/09) :
  **la veille a trouvé un défaut chez nous, dans le bloc qu'aucun audit n'avait encore regardé.**
  Le T7 n'était pas monté, la journée s'est faite depuis un clone `--depth 1` du dépôt dans le scratchpad.
  **(1) Ce qui a été regardé.** Cinq sites capturés au protocole DevTools en haut de page, section de
  contenu et bas de page, en desktop 1280 ET en mobile 390, plus la liste Awwwards du moment :
  prodrive.com, tonykart.com, kartrepublic.com, ming.watch, wrc.com. Chaque capture a été relue avant
  d'écrire quoi que ce soit, le code n'a été ouvert qu'ensuite pour comprendre les mécanismes.
  L'angle a été choisi parce que le bas de page n'avait jamais été benchmarké : les veilles précédentes
  ont regardé les heros et les cartes (16/08) puis la matière photographique (19/08), et le dernier audit
  en date portait sur les liens (24/08). Jamais sur la dernière chose qu'un visiteur voit.
  **(2) Le défaut, et comment la veille l'a fait apparaître.** Chez Prodrive la page ne se termine pas
  sur la grille de liens : une **bande de signature** vient après, sur son propre fond (presque noir
  contre le blanc de la grille), avec la ligne de marque en capitales et un tracé technique géant en
  contour qui déborde par la gauche. Les deux blocs ne peuvent pas se toucher, c'est le SOL qui change.
  En revenant sur TPRacing : notre `.signature-charte` (filet + emblème or, reprise des bas de page de
  la charte) et la rangée logo / réseaux / liens étaient collées à **0 px d'encre**, sur les 5 pages et
  à toutes les largeurs mesurées (320 à 1680), alors que ce même pied laisse déjà 26 px entre cette
  rangée et la ligne légale. En mobile 390 ça se voyait : le TP or de la signature tombait juste
  au-dessus du TP RACING blanc, **le même monogramme deux fois dans 80 px**. C'est la règle du 10/08
  (« deux blocs de nature différente ne se touchent jamais ») restée non appliquée à l'intérieur du pied.
  **(3) Le correctif.** `padding-bottom: 26px` sur `.signature-charte`, soit le pas vertical déjà en
  place dans ce bloc (`.foot-grille` a le même), pas une valeur choisie à l'œil. Une déclaration, dans
  styles.css, donc les 5 pages d'un coup. Écart d'encre entre l'emblème et le logo mesuré à **26 px**
  contre 0 avant, sur les 5 pages en 390 et en 1280 ; capture avant/après regardée : la signature lit
  enfin comme un filet qui CLÔT la page au-dessus du pied, et non comme un ornement posé sur la tête
  du logo.
  **(4) La fausse piste, écartée par la mesure.** Le premier réflexe était de masquer l'emblème de
  signature sous un point de rupture mobile, puisque le défaut se voyait surtout à 390. Mesuré avant
  d'agir : l'écart entre les deux marques vaut 0,77 à 0,83 fois la largeur de l'écran de 390 à 900 px,
  donc il est **constant en proportion** et aucune largeur seuil n'existe. Ce n'était pas la largeur,
  c'était le contact. Un point de rupture aurait été une valeur inventée pour un problème mal nommé.
  **(5) Ce que la veille a versé au backlog** (4 idées retenues, 4 écartées avec leur motif, section
  « Idées de la veille 04/09 ») : le chiffre géant en filigrane derrière le nom d'un événement (WRC),
  la ligne de marque comme dernier mot de la page (Prodrive), la signature manuscrite du fondateur en
  guise d'accroche (Kart Republic, qui confirme l'item « scan de la signature » du 18/07). Les trois
  attendent du contenu ou une décision de Thomas et **rien n'a été publié à ce titre**. Écartés : les
  logos de presse nus de MING (nos 3 cartes citent des articles, pas des rédactions-partenaires), le
  hero-actualité de Tony Kart (suppose un flux nourri, et l'accroche identitaire a été validée le 09/07),
  le glyphe de lien tiré du logo (déjà fait, notre slash), et les icônes de réseaux aux couleurs des
  plateformes vues chez Kart Republic, contre-exemple qui confirme nos six carrés biseautés monochromes.
  **(6) Vérifications.** 5 pages x 6 largeurs (320, 375, 390, 620, 1280, 1680) = **30 mesures, 0
  débordement, 0 texte peint hors de sa boîte, 0 ratio d'image faux, 0 image cassée, 0 erreur console**.
  Écarts du pied relus page par page. Puis prod : build Pages `built` et marqueur de contenu comparé
  entre le dépôt et le fichier servi.
  **(7) Rig, la leçon du jour, coûteuse.** Le neutraliseur de reveals `*{opacity:1;visibility:visible;
  transform:none}` injecté avant chaque capture **détruit la géométrie des SVG** : le path de l'emblème
  TP porte un `transform="matrix(1,0,0,-1,105,39.9)"` en attribut de présentation, qu'un `transform:none`
  en CSS écrase. L'emblème du pied sortait donc ABSENT des captures (zéro pixel or mesuré dans la zone)
  alors que le DOM le donnait à 34x24 px en #D49726 : un faux défaut « emblème invisible depuis
  toujours » qu'on a failli aller corriger. Neutraliseur corrigé en `:not(svg):not(svg *){...}` et
  emblème confirmé au pixel (332 pixels or à l'emplacement mesuré). **Un neutraliseur de capture ne
  touche jamais aux SVG.** Autres notes d'outillage : wrc.com garde son bandeau OneTrust malgré la
  neutralisation (captures voilées d'un panneau blanc central), kartrepublic.com rend son hero en vidéo
  qui ressort en aplat noir en headless, et deux Chrome headless résiduels de sessions Claude
  précédentes occupaient déjà le port 9222, donc le harnais du jour a donc été lancé sur le **port 9333**
  plutôt que de tuer des processus sans accord (question déjà posée au Journal du 01/09).

- 2026-09-01 (routine feed Insta, `maj-feed-insta-site`) : **sixième run sans lecture possible, et le
  diagnostic posé le 24/08 est à corriger.** Ce matin `pgrep -x "Google Chrome"` répond OUI, ce qui
  laissait croire que le navigateur était enfin ouvert et que le blocage venait de l'extension. Vérif
  faite : le seul processus Chrome de la machine est une instance **headless** lancée le 30/08 à 23h41
  par une session Claude précédente (`--headless=new --remote-debugging-port=9222` sur un profil jeté
  dans le scratchpad), c'est-à-dire un reliquat de mon propre harnais de captures. Aucune instance
  interactive ne tourne. L'extension, elle, est bien présente en **1.0.85** dans le **Profil 2** du
  Chrome de Thomas : le problème n'a jamais été là. (Piège de lecture : les extensions se lisent dans
  `Secure Preferences`, PAS dans `Preferences` — chercher dans le mauvais fichier fait croire qu'aucun
  profil ne l'a installée.)
  **Leçon de méthode, à retenir contre la note du 24/08 : `pgrep` ne suffit pas à dire si le Chrome de
  Thomas est ouvert**, il faut exclure les processus portant `--headless` (`ps -Ao command | grep
  "MacOS/Google Chrome" | grep -v Helper | grep -v -- "--headless"`), sinon un reliquat de session
  automatisée fait conclure l'inverse de la réalité.
  Le T7 était monté et le dépôt à jour avec l'origine, donc rien ne bloquait côté écriture : le blocage
  reste la LECTURE d'Instagram. La grille de `pilote.html` est toujours figée sur les 3 posts du 25/07
  (DbDIlw9DNT-, Da0czcVDLSv, DavPpbfjFkZ). Aucun fichier du feed n'a été modifié, seule cette ligne
  l'est. Les modifications non validées trouvées dans le dépôt (collage-origines.webp et les logos
  WebP de la routine design) n'ont pas été touchées.
  ❓ EN ATTENTE DE THOMAS, inchangé depuis le 24/08 : la routine a besoin que **Chrome soit ouvert avec
  le volet Claude connecté** au moment du déclenchement (lundi 10 h). Trois options : (1) ouvrir Chrome
  le lundi avant 10 h ; (2) m'autoriser à le lancer moi-même en début de routine, ce que je ne fais
  toujours pas faute d'accord ; (3) déplacer l'horaire. Deux points neufs à trancher au passage :
  le processus headless du 30/08 tourne encore depuis deux jours et n'a plus aucune utilité, je ne le
  tue pas sans accord (`kill 20108`) ; et si l'option (2) est retenue, il faudra viser le **Profil 2**,
  c'est lui qui porte l'extension.

- 2026-08-24 (routine, AXE B : audit, dimension **liens internes et externes**, la dernière remontait au
  25/07 et les partenaires changent de site, 19/08 était un jour C, 18/08 un jour A, 17/08 un jour B,
  pas de run du 20 au 23) : **une tuile de la bande partenaires envoyait chez le voisin.**
  Le T7 s'est démonté en cours de run, comme le 18/08, la journée s'est faite depuis un clone du dépôt
  dans le scratchpad.
  **(1) Le périmètre, mesuré.** 49 URL externes uniques, 68 liens internes, 203 références d'assets sur
  les 5 pages plus sitemap.xml, robots.txt, llms.txt, styles.css et le manifeste. Côté interne, **rien à
  signaler** : 0 fichier absent, 0 ancre morte, 0 asset manquant, et **les 78 liens externes portent tous
  `rel="noopener"`, sans exception**.
  **(2) Le défaut réel, et pourquoi il était invisible.** La tuile **SMD** de la bande partenaires pointait
  vers `hexagonemotors.fr`, c'est-à-dire le site du partenaire affiché juste au-dessus. Le lien répondait
  200, donc aucun contrôle de code de statut ne pouvait le voir. Il a fallu **lire le contenu des sites**
  pour le trouver : hexagonemotors.fr est un concessionnaire automobile qui ne mentionne SMD nulle part.
  Identification : registre des entreprises, **SARL SERVICE MATERIEL DISTRIBUTION, SIREN 498 226 968,
  965 route du Pont 69330 Jons, NAF 3312Z**, réparation de matériel de voirie et de nettoyage, ce qui
  colle à l'écosystème des autres partenaires (pompes, bobinage, canalisations). Leur site
  `servicematerieldistribution.com` porte le **même SIRET** et un **logo identique au fichier `smd.webp`**
  de la bande. Il a été **créé en février 2025, après la construction de la bande**, ce qui explique le
  lien de dépannage d'origine. Corrigé sur les 2 occurrences (lot visible et copie de boucle), avec le
  canonique déclaré par leur site, le domaine nu sans www. **Leçon : un audit de liens qui ne regarde que
  les codes de statut ne trouve pas un lien qui mène au mauvais endroit. Il faut comparer ce que la tuile
  ANNONCE et ce que la page d'arrivée DIT.**
  **(3) Le deuxième défaut, laissé à Thomas.** `facebook.com/thomas.pne.9` renvoie « Ce contenu n'est pas
  disponible pour le moment » à tout visiteur non connecté. Vérifié contre un **témoin** : un profil public
  connu s'affiche entièrement dans la même session de capture, donc ce n'est pas un blocage anti-robot, et
  la version mbasic échoue elle aussi. Le lien est à 7 endroits, dont le `sameAs` du JSON-LD de pilote.html.
  Rien n'a été touché : soit le profil redevient public côté Facebook, soit le réseau sort du site, et
  cette seconde option touche la règle des 6 icônes au pied de toutes les pages. Question posée au backlog.
  **(4) Ce qui a été vérifié EN REGARDANT, pas en supposant.** Les 12 sites de partenaires répondent 200
  **avec leur propre titre et leur propre contenu**, aucun domaine parqué, aucune redirection hors domaine.
  Les réseaux ont été ouverts en Chrome headless piloté en DevTools : Instagram (profil vivant, 74 abonnés,
  bio « Driver #47 »), TikTok (vivant, 15 abonnés), Twitch, YouTube (« Thomas Papone »), et la page
  LinkedIn de l'association qui affiche bien « TPRacing - Thomas Papone Racing ». Les 5 permaliens
  Instagram sont vivants : les 2 reels de l'accueil appartiennent à **myciteemedia** et correspondent mot
  pour mot à la carte « interview en deux parties », les 3 de pilote.html à thomaspaponeracing. Les 2
  articles du Progrès sont en ligne, **titres et dates identiques à ce que les cartes citent**, au
  toponyme « Lapeyrouse » près.
  **(5) Fausses pistes écartées, pour ne pas les re-chasser.** Le LinkedIn personnel renvoie sur l'authwall,
  c'est le comportement normal pour un visiteur déconnecté et l'URL reste juste, elle est reconduite dans
  le paramètre de redirection. Les 15 « ancres absentes » du premier harnais sont des `@id` de JSON-LD, pas
  des ancres de navigation. Le lien vers la politique GitHub redirige vers `/en/`, la forme sans locale est
  la bonne. Les 5 tuiles sans lien ont été réexaminées une par une : GPI a bien un domaine, `gpi-incendie.fr`,
  mais il ne sert qu'un gabarit Webador non publié, et rien n'a été trouvé pour AMS Rénov, Les Frang'Ain,
  DMPI et Midas Lyon Tête d'Or, donc les 5 restent des blocs sans lien.
  **Vérifications** : 5 pages x 6 largeurs (320 à 1680) = 30 mesures, **0 débordement réel**
  (`scrollWidth` égal à `innerWidth` à 1280), 0 ratio d'image faux, la seule image « cassée » est `.lb-img`,
  la lightbox au repos, déjà connue, **0 erreur console sur les 5 pages**, et chaque logo de la bande a été
  relu dans le DOM rendu pour confirmer qu'il mène à sa propre société. Prod prouvée par **shasum identique
  entre le dépôt et `index.html` servi**, build Pages en `built`.
  **Rig, leçons neuves.** (a) Sur Chrome 151, **`/json/new` du protocole DevTools exige une requête PUT**,
  un GET renvoie 405 et casse tout le harnais de capture. (b) Instagram sert **exactement le même shell de
  611 ko à curl** quelle que soit l'URL, y compris sur `/embed/captioned/`, donc **aucun test d'existence
  ne peut passer par curl** sur ce domaine, il faut rendre la page. (c) Mon détecteur de débordement
  signale `.trust-piste`, `.trust-lot` et `.trust-tile` sur l'accueil : la bande partenaires est
  volontairement plus large que l'écran dans `.trust-band`, qui est en `overflow: hidden` (mesuré) →
  **à ajouter au filtre de décor des harnais**, à côté de `.marquee`, `.mot-geant` et `.hero-num`.
  **Rappel resté sans réponse** : `collage-origines.webp` est toujours modifié et non commité sur le SSD,
  invérifiable aujourd'hui puisque le T7 s'est démonté.

- 2026-08-24 (routine feed Insta, `maj-feed-insta-site`) : **la routine ne lit plus le profil depuis un
  mois, Google Chrome est simplement ÉTEINT à l'heure de déclenchement.** Les outils du Chrome connecté
  répondent « not connected » (deux tentatives), et un `pgrep` confirme qu'aucun processus Google Chrome
  ne tourne sur la machine : ce n'est ni l'extension ni la session Instagram, c'est le navigateur qui
  n'est pas lancé. Même message aux déclenchements des 23/07, 27/07, 03/08 et 17/08, soit **cinq runs
  consécutifs sans lecture possible**. La grille de `pilote.html` est donc figée sur les 3 posts posés
  le 25/07 (DbDIlw9DNT-, Da0czcVDLSv, DavPpbfjFkZ), et personne n'en avait été averti puisque la routine
  est conçue pour s'arrêter en silence. Aucun fichier du feed n'a été modifié ni poussé aujourd'hui,
  seule cette ligne l'est. Le repli « clone GitHub » ne sert à rien ici : le blocage est la LECTURE
  d'Instagram, pas l'accès au dépôt (le T7 était monté et à jour).
  ❓ EN ATTENTE DE THOMAS : la routine a besoin que **Chrome soit ouvert, avec le volet Claude connecté**,
  au moment où elle se déclenche (lundi 10 h). Trois options au choix : (1) ouvrir Chrome le lundi matin
  avant 10 h ; (2) m'autoriser à lancer Chrome moi-même en début de routine, ce que je ne fais pas
  aujourd'hui faute d'accord (ouvrir une application sur son Mac en son absence n'est pas anodin, et cela
  ne reconnecte le volet Claude que si la session y est déjà signée) ; (3) déplacer l'horaire sur un
  créneau où il est sûr d'être devant sa machine. Sans l'une des trois, le feed restera figé.

- 2026-08-19 (routine, AXE C : veille par captures ; 18/08 était un jour A, 17/08 un jour B, la dernière
  veille datait du 16/08) : **l'or ne tient pas comme encre sur le blanc cassé.** Angle neuf du jour :
  la MATIÈRE PHOTOGRAPHIQUE, comment un site fait exister ses images. Trois sites réellement regardés
  (Spa-Francorchamps, Circuit Dijon-Prenois, Darren Heath), en desktop 1280 et mobile 390.
  **(1) Ce que la veille a donné.** Spa sert le même slogan en CONTOUR blanc sur sa vidéo nocturne de
  desktop et en PLEIN blanc sur sa photo diurne de mobile : le contour n'est pas leur style, c'est leur
  réglage. Darren Heath en fait la démonstration par l'échec, sa ligne de titre fine se dissout là où la
  photo s'éclaircit. Dijon oppose « 50 ANS » plein et « DE PASSION » en contour dans un même titre, mais
  sur du NOIR. Conclusion transposable : **plein ou contour est un réglage de CONTRASTE dicté par le
  fond.** Quatre idées consignées au backlog, trois écartées avec leur motif (le badge de catégorie
  jaune de Spa introduirait un second accent, l'italique penché est un langage étranger à Korataki,
  le chiffre d'anniversaire ne dit rien pour une structure née en 2021).
  **(2) Le défaut que ça a fait trouver, et sa correction.** Mesure sur nos pages : **l'or #D49726 sur
  le blanc cassé #F6F7FC vaut 2,38:1**, et 2,50:1 sur le blanc pur des cartes, donc sous les deux
  seuils utiles (3:1 grands textes, 4,5:1 petits). Neuf éléments porteurs d'information étaient dans ce
  cas et sont corrigés : les **surtitres des sections claires** (« Le parcours » et « Sur Instagram » sur
  pilote.html, « En attendant » sur la 404), les **libellés de presse** (source et date des 3 articles),
  les **flèches de lien externe** des cartes de presse, le **survol** de ces cartes (le mot passait en or
  sur blanc au moment précis où on interagit ; la récompense est désormais portée par l'anneau or seul),
  l'**état actif de la nav sur fond clair** (le filet or qui glisse sous le lien portait déjà le signal,
  la couleur du mot était redondante) et les **trois chiffres de la bande** (2021 / 3 / 1). Règle posée
  une fois pour toutes, sur le sélecteur partagé : sur fond clair l'encre est marine, l'or reste le
  SIGNE (pastille damier, liseré, filet, anneau, arête) ; sur fond sombre l'or redevient l'encre.
  C'est la doctrine du damier du 18/08 étendue à tout l'or.
  **(3) Les chiffres géants, décidés en regardant.** Quatre variantes construites et comparées côte à
  côte avant de trancher : contour or actuel (pâle, creux), contour marine seul (lit comme un dessin
  technique et efface l'accent), plein marine nu (banal), **plein marine + liseré or de 2 px sur
  l'arête** (retenu). Le chiffre devient enfin l'élément fort de sa bande, l'or garde son rôle de trait.
  **(4) Une fausse piste écartée sur données** : assombrir l'or pour lui faire passer le seuil. Un or
  ramené à 4,5:1 tombe à **#93691A**, un bronze olive qui n'est plus la couleur de la charte. On ne
  corrige pas un contraste en déplaçant une couleur de marque.
  **(5) SIX FAUX POSITIFS attrapés, et la leçon de méthode qui va avec.** Le premier audit déterminait
  le fond en remontant le DOM jusqu'à un `background-color` opaque. Sur ce site presque tous les fonds
  sont des photos, des dégradés ou des voiles : `backgroundColor` vaut `rgba(0,0,0,0)` partout et la
  remontée finit sur le blanc du `body`. Il annonçait donc en échec le **47 géant** du hero pilote, la
  tuile **« Plus d'images »**, les libellés **Instagram**, et les deux mots or des accroches
  (« transmet », « Papone ») — tous en réalité posés sur du sombre, entre **5,51 et 7,37:1**, donc
  parfaitement contrastés. Deux avaient déjà été « corrigés » avant que la mesure au pixel ne le
  démente : ils ont été remis en l'état. **Le fond d'un élément se mesure au PIXEL sur la capture
  rendue**, en excluant les pixels proches de l'encre, jamais par la structure. Le 47 géant et le 404
  géant restent donc en contour or creux, mesurés et intacts.
  **Vérifications** : 5 pages × 7 largeurs (320 à 1680), **0 erreur console, 0 ratio d'image faux, 0
  débordement horizontal** (les seuls signalements sont le marquee incliné et le mot géant « 47 »,
  volontairement plus larges que l'écran dans un parent qui les coupe, déjà consignés le 18/08) ;
  contraste re-mesuré au pixel après correction sur les 5 pages, plus aucun élément sous son seuil ;
  captures desktop 1280 et mobile 390 regardées avant/après sur la bande de chiffres et les cartes.
  **Rappel resté sans réponse** : le collage `collage-origines.webp` du 11/08 est toujours modifié et
  non commité sur le SSD, en attente de la décision de Thomas.

- 2026-08-18 (routine, AXE A : amélioration, finition design ; 17/08 était un jour B et 16/08 un jour C) :
  **la barre or pleine des cartes blanches, seule signature de gabarit qui restait sur l'accueil.**
  Journée en deux temps, parce que le run du 17/08 s'était arrêté sans commit.
  **(1) Le correctif du 17/08 est vérifié et publié.** Le SSD portait 8 fichiers modifiés non commités,
  datés du 17/08 à 12 h 03, et la prod servait encore la version du 16. Vérification avant de publier
  quoi que ce soit, et le défaut était sérieux : les 5 pages sont capturées SANS JavaScript (copies
  privées de leurs balises `<script>`, servies en local), et l'accueil d'avant le correctif ne montre
  **rien d'autre que le voile d'intro** : l'emblème et le tracé de circuit, pour toujours. Cause :
  `#intro` est levé par le JS, et `.rvl` part de `opacity: 0` sur **44 éléments de l'accueil, 21 de
  pilote.html, 5 de contact.html**. Sans script, le site n'existait pas. Le correctif du 17/08 est bon :
  une classe `js` posée sur `<html>` par le premier script de chaque page, et des règles `html:not(.js)`
  qui rendent tout d'emblée quand elle n'arrive jamais. Vérifié aussi : le piège à focus de la lightbox
  suit maintenant l'ordre du DOM (fermer, précédent, suivant), le jeu de la 404 tourne toujours après
  retrait du code de record devenu mort le 25/07 (rien ne l'affichait plus depuis le retrait de jeu.html),
  et les mentions légales ne parlent plus que de la seule information réellement stockée. Publié le 18/08.
  **(2) Amélioration du jour.** Constat en regardant l'accueil : deux rangées de trois cartes blanches
  (les 3 arguments partenaires, les 3 articles de presse) sont **exactement la même recette mesurée** :
  fond blanc, filet 1 px à 10 %, **barre or pleine de 3 px en tête**, même padding, même survol. Six
  plaques identiques, et la barre d'accent en tête d'une carte blanche est la signature de carte la plus
  générique qui existe. Mesure faite au passage : c'était aussi le seul endroit du site où l'or sert
  d'**aplat sur du clair** (partout ailleurs il est trait, contour, texte ou damier), et à l'intérieur
  même de la carte de presse, les deux boutons « Partie 1 / Partie 2 » sont biseautés alors que la carte
  qui les porte est un rectangle nu. Remplacée par le **liseré damier** : 6 px de haut, cellules de 3 px,
  marine + or. Deux décisions valent plus que le correctif. **(a) La recette n'est pas choisie, elle est
  reprise.** Le damier maison existe en deux versions : or sur transparent (pastilles, marquee, liseré du
  hero) et **marine + or opaque** (`.ligne-course::after`, la tête de la ligne de course). Les quatre
  variantes ont été construites et REGARDÉES avant de trancher : sur blanc, l'or-sur-transparent donne un
  ruban jaune pâle qui lit « taxi », et en 3 px de haut il ne lit plus qu'en pointillés, c'est-à-dire une
  bordure dashed, un gabarit remplacé par un autre. Seule la version marine + or tient sur un fond clair,
  et c'est justement celle que le site réserve déjà à son unique élément posé sur du clair. **La géométrie
  suit la règle maison** : la tuile conique vaut le double de la cellule, donc 6 px de haut = deux rangées
  de 3 px. **(b) La règle est posée sur le sélecteur déjà partagé** par les deux familles
  (`.part-carte, .presse-carte`), pas recopiée deux fois : une carte future ne peut pas retomber dans la
  barre pleine par oubli. Même logique que `main ul` le 11/08 et que la coupe Bebas unique le 09/08.
  **Un effet de bord attrapé avant publication** : le liseré est un fond, et le papier n'imprime pas les
  fonds. Sans filet, la carte se serait ouverte par le haut sur la feuille de style d'impression de marque
  (19/07). Une règle `@media print` masque le liseré et redonne un filet or plein de 2 px, qui, lui,
  s'imprime comme une bordure ; vérifié en rendant le PDF de l'accueil (14 pages) et en REGARDANT les
  pages 7 à 9. Vérifications : 5 pages × 7 largeurs (320 à 1680) via un harnais d'iframes, **0 texte hors
  de sa boîte, 0 ratio d'image faux, 0 débordement non décoratif** (les seuls signalements sont les SVG de
  filigrane, les mots géants et la bande de logos, tous volontairement plus larges que l'écran dans un
  parent qui les coupe), console sans erreur, captures desktop 1280 et mobile 390 regardées avant/après,
  puis prod contrôlée par le build `built` du commit, par les marqueurs de contenu dans les octets servis
  ET par relevé des styles calculés sur la page en ligne (6 cartes, 6 px, marine + or).
  **Une fausse piste écartée sur données** : l'item `corner-shape: bevel` du backlog (la version native du
  biseau maison, qui ne rognerait ni outline ni ombre) est refusé et coché. Le browser-compat-data de MDN,
  lu ce jour, donne Chrome et Edge 139+ mais **Firefox `false` et Safari `false`, donc iOS `false`**. Un
  signe de direction artistique que l'iPhone ne verrait pas n'est pas un signe de direction artistique.
  **Une alerte détectée et refutée** : le détecteur de texte hors boîte signale le « 404 » géant sur les
  7 largeurs (jusqu'à +206 px). Mesure faite : le chiffre déborde de sa COLONNE, comme son propre
  commentaire de code l'annonce, mais reste dans l'écran (1389 px sur 1680 ; 12 px de marge à 320 px).
  Rien à corriger : le détecteur du 12/08 ne sait pas distinguer un débordement voulu d'un accident,
  c'est à la mesure de trancher.
  **INCIDENT MATÉRIEL, à savoir avant le prochain run** : le SSD T7 s'est démonté en cours de journée
  (`/Volumes/ TPT7` a disparu, seul `Macintosh HD` restait monté). Le travail a continué depuis un clone
  du dépôt dans le scratchpad, comme la routine le prévoit, et **tout est poussé**. Conséquence pour
  Thomas : la copie du site sur le SSD est maintenant EN RETARD de deux commits, et elle porte toujours
  ses modifications locales non commitées (le collage `collage-origines.webp` du 11/08, toujours en
  attente de sa décision). **Au prochain branchement du T7, faire `git pull` dans « Site TPRacing » avant
  toute modification**, sinon les deux versions divergent.

- 2026-08-16 (routine, AXE C : veille par captures ; 15/08 et 12/08 étaient des jours A, 11/08 un jour B,
  la dernière veille datait du 10/08, la semaine en réclamait une) : **« en un coup d'œil » — une donnée
  qui n'existe qu'au survol n'existe pas.** Angle du jour : la maison qui organise le championnat que
  Thomas vise. Six sites approchés, cinq réellement regardés en captures (caterhamcars.com en desktop 1280
  ET mobile 390, lemansclassic.com, mygale.fr qui redirige sur Ligier, rapha.cc, sodikart.com en
  contre-exemple), captures relues une par une avant d'écrire quoi que ce soit, code lu seulement ensuite.
  **Ce que la veille a trouvé dans le site.** Le bloc « NOS CHAMPIONNATS EN UN COUP D'OEIL » de
  caterhamcars.com/fr/sport-automobile affiche en permanence tout ce qui distingue ses trois championnats
  (niveau, courses, tours, pilotes, support) en paires étiquette/valeur séparées de filets fins, le niveau
  porté par un `<progress value="10" max="50">` natif. En revenant sur l'accueil TPRacing avec cet œil, la
  section « Trois disciplines, un seul cap » ne disait plus rien au repos : sa seule ligne factuelle
  (« National / X30 Senior », « iRacing / entraînement hebdo », « FEED Racing France / Magny-Cours 2024 »)
  était escamotée en `transform: translateY(101%)` et ne remontait qu'au survol de la souris. Le
  `:focus-within` prévu comme secours clavier ne pouvait JAMAIS se déclencher : les cartes ne contiennent
  aucun élément focusable. Capture d'avant à l'appui : au repos, à 1280, les trois cartes sont
  interchangeables (photo, badge chiffré, titre, paragraphe) et aucune ne dit dans quoi Thomas court. Le
  mobile, lui, montrait la ligne en permanence depuis le 18/07 — c'était donc le desktop l'exception.
  **Correctif.** La ligne devient permanente sur toutes les largeurs (règle de survol, règle mobile et
  règle reduced-motion supprimées : il n'y a plus rien à révéler, donc plus rien à couper).
  **Défaut de second ordre débusqué par la mesure, et c'est le vrai enseignement du jour** : le voile sous
  la ligne avait été calibré pour un texte fugitif, pas pour un texte qu'on lit. Contraste mesuré de l'or
  #E8B451 sur les photos, une fois la ligne permanente : **3,86:1 en médiane et 2,81:1 sur le décile clair
  de la carte karting**, sous les 4,5:1 exigés pour ce corps (Bebas ~15 px). Voile repris en
  `linear-gradient(0deg, rgba(7,11,29,.95) 0%, rgba(7,11,29,.9) 54%, transparent 100%)` avec 34 px de
  retrait haut au lieu de 30 : remesuré à **8,80 / 6,40 (karting), 9,92 / 5,65 (simracing), 9,43 / 6,65
  (automobile)** en médiane et décile clair. La photo reste visible au-dessus, le voile n'est pas une barre.
  **Écarté sciemment** : reprendre le liseré d'accent que Caterham pose sur l'arête haute de chaque carte
  (barre lime en dégradé). C'est pourtant du vocabulaire maison (liseré or sur l'arête), mais posé à
  l'identique sur trois cartes voisines il redevient signature de gabarit, exactement la leçon du 09/08 sur
  la pastille damier ; ces cartes avaient besoin d'information, pas d'un troisième signe doré. Écarté aussi
  le `<progress>` de niveau : aucune échelle réelle à y mettre, une jauge inventée serait le compteur vide
  interdit le 03/08. Trois idées restent au backlog en attente de contenu de Thomas (bande « prochaine
  échéance » sous la nav, chiffre unique surdimensionné souligné d'un filet or, hero par la matière).
  **Vérifications** : 5 pages × 6 largeurs (320, 375, 390, 768, 1280, 1680) = 30 mesures, 0 débordement de
  boîte, 0 texte peint hors de sa case, 0 ratio d'image faux, 0 erreur console ; le seul signalement est le
  47 géant du hero de pilote.html, décor `aria-hidden` volontairement plus large que la colonne (déjà acté
  le 02/08 — le filtre de décor du harnais doit inclure `.hero-num`). Captures avant/après regardées en
  desktop 1280 et mobile 375. Prod vérifiée après build.
  ⚠️ Outillage du jour : `timeout` n'existe pas sur ce Mac (les boucles de capture échouaient en silence) ;
  Chrome headless écrit bien le PNG mais NE REND PAS LA MAIN, il faut lancer, laisser le tool expirer, puis
  `pkill` ; au-delà de deux instances headless en parallèle plus aucune capture n'aboutit.

- 2026-08-15 (routine, AXE A : amélioration, chantier du backlog hérité de la demande de Thomas
  du 08/08 ; 12/08 était un jour A, 11/08 un jour B, 10/08 un jour C, pas de run les 13 et 14,
  l'app était fermée) : **les trois cartes Open Graph refaites d'un bloc : plus un seul texte du
  site en Bebas Middle.** C'étaient les derniers pixels où la coupe fine rejetée par Thomas
  (« ça fait présentation Claude IA ») survivait, cuite en dur dans les JPG depuis le 12/07
  (accueil, pilote) et le 20/07 (contact). Les scripts d'origine n'existant plus, tout a été
  reconstruit depuis les photos sources (CLV_0089 pour l'accueil, la découpe simu du hero pour
  le pilote, CLV_2190 pour contact), en recalant le résultat SUR MESURE sur les cartes en ligne :
  géométrie relevée au pixel (liseré or de 3 px au bord, logo blanc de 135 px à (67,52), pastille
  damier 4x2 de cellules de 9 px or/blanc, kicker cap 25 à y368, titre Korataki cap 63 lignes à
  y397/y489, filet et url or à y574), corps du titre retrouvé par calcul (« THOMAS » recalculé à
  648 px contre 650 mesurés sur la carte d'origine, même corps de 78), et position des sujets
  recalée par template matching entre ancienne et nouvelle carte (résidus finaux de 0 à 8 px sur
  les trois). L'interlettrage des labels suit la règle DA du 09/08 : celui de la Middle d'origine
  résolu numériquement sur la carte en ligne, puis resserré de 12 % pour la Bold. **La famille est
  au passage UNIFIÉE** : la carte contact du 20/07 avait son propre corps de titre et son propre
  kicker plus petits, elle reprend la géométrie des deux autres (règle mesurée sur l'original :
  ligne la plus large calée à 1097 px, plafond cap 63, ce qui rend au contact un cap 58 très
  proche de ses 59 d'origine). **Un défaut évité de justesse et corrigé proprement** : sur la
  carte accueil d'origine, la lisibilité de la fin du kicker tenait à un creux sombre de la
  photo ; le recadrage recalé n'a plus ce creux au même endroit et le pod APPROTECH clair
  remontait derrière « MOBILE » (blanc sur gris 185). Ombre marine elliptique très feutrée posée
  derrière la ligne : le fond sous les lettres passe à 106-122, et le blanc pur du carénage juste
  dessous reste à 246, mesuré avant après. Poids finaux 108/69/103 Ko contre 107/67/103 : la
  vitrine sociale ne s'alourdit pas. Vérifs : comparatifs ancien/nouveau empilés REGARDÉS pour
  les trois cartes, zooms relus sur pastille, kicker, filet et url, famille des trois côte à côte
  regardée, JPEG revalidés en 1200x630, les métas des 5 pages n'ont pas bougé (mêmes URLs, mêmes
  dimensions déclarées), build Pages « built » et les trois fichiers en 200 avec le bon
  content-length EN PROD. Le chantier avait été bloqué le 09/08 par la perte des scripts
  d'origine : celui d'aujourd'hui est archivé sur le T7 (TPRacing/og_build.py, à côté de
  sting.jsx), la prochaine régénération ne repartira pas de zéro. Hors scope, déjà signalé :
  le collage-origines.webp modifié du 11/08
  dort toujours dans l'arbre de travail du T7, non commité, en attente de la réponse de Thomas
  (question au Journal du 12/08).

- 2026-08-12 (routine, AXE A : amélioration, finition design ; 11/08 était un jour B et 10/08
  un jour C) : **du texte qui ne tenait pas dans sa case, sur la dernière case de la galerie.**
  La journée est partie d'un simple regard sur les captures de l'accueil : dans la galerie
  marine, le handle `@thomaspaponeracing` de la tuile « Plus d'images » traversait la bordure
  droite de sa propre tuile. Mesure ensuite, sur 14 largeurs de 320 à 1680 px, avec la largeur
  du TEXTE et pas celle de sa boîte (`Range.getBoundingClientRect`) : **le handle sortait de sa
  case sur 9 largeurs sur 14, jusqu'à 153 px à 950 px de fenêtre**, c'est-à-dire un texte de
  363 px peint dans une case de 211 px. Cause : `font-size: clamp(.68rem, 2vw, 1rem)`, une
  taille indexée sur la FENÊTRE, alors que la largeur de la case est décidée par le nombre de
  colonnes de la galerie, qui change par paliers (3, puis 2 sous 900 px, puis 1 sous 620 px).
  Les deux ne peuvent pas coïncider : juste après un palier la case rétrécit d'un coup, la
  taille du texte non. Symétriquement, à 620 px de fenêtre, la case fait 546 px et le texte y
  était minuscule. **Corrigé par construction** : `container-type: inline-size` sur la tuile et
  `font-size: min(1rem, 4.25cqi)`, coefficient calculé sur le rapport mesuré largeur-de-texte /
  taille-de-police du Korataki bold en capitales (22,70), moins 4 % de marge. Le texte se cale
  désormais entre 9 et 14 px à l'intérieur de sa case sur les 14 largeurs, et le maximum reste
  1 rem pour ne pas grossir dans les grandes cases. Filet de sécurité ajouté (`max-width:100%`
  + `text-overflow: ellipsis`) pour qu'un cas non prévu se coupe DANS la case au lieu de la
  traverser, plus l'ancienne déclaration `clamp()` conservée juste avant comme repli pour un
  navigateur sans unités de conteneur. **Deuxième défaut de la même famille, trouvé dans la
  foulée** : la légende de la vidéo, « Roulage monoplace / SERA Racing Academy, Le Luc 2024 »,
  est en `nowrap` + `text-overflow: ellipsis` et se faisait donc AMPUTER de son lieu et de son
  année sur tout téléphone de 390 px et moins (365 px de texte pour 343 px utiles). En colonne
  unique elle passe maintenant sur deux lignes plutôt que d'être coupée ; les autres largeurs
  ne bougent pas. **Finition de DA** : la tuile « Plus d'images » était la seule case de la
  grille sans brackets d'angle or, donc une plaque rapportée au milieu de huit photos cadrées.
  Elle reprend la classe `frame` existante, donc exactement les mêmes brackets et le même
  écartement au survol que les photos, sans une ligne de CSS nouvelle. **Détecteur ajouté au
  harnais de vérification, et PROUVÉ** : un contrôle de débordement qui compare les rectangles
  d'éléments ne voyait rien ici, la boîte du span faisant sagement la largeur de sa case
  pendant que seul le texte peignait dehors ; le nouveau contrôle compare le rectangle du
  TEXTE à celui de son élément. Passé sur la version d'avant le correctif, il retrouve le
  défaut (+155 px à 950, +58 px à 1280) ; passé sur les 5 pages en 320 / 390 / 768 / 1280 /
  1680, il ne signale plus rien. Vérifs : 5 pages × 6 largeurs, 0 débordement, 0 ratio d'image
  faux, 0 erreur console, captures desktop 1280 et mobile 390 REGARDÉES avant et après, puis
  prod.
  **QUESTION POUR THOMAS (rien n'a été publié) :** le fichier `assets/img/collage-origines.webp`
  du SSD a été remplacé le 11/08 à 23 h 52 par une version très différente, non commitée, à
  côté d'une sauvegarde `collage-origines-ambre-avant-11-08.webp` de la version en ligne.
  La nouvelle est carrée (1600 × 1587 au lieu de 1800 × 590), pèse 244 Ko au lieu de 76,
  et surtout elle garde les couleurs d'origine de plusieurs photos (kart bleu, logo rouge,
  herbe verte) là où la version en ligne est un duotone or/marine strict. Comme la routine
  ne publie pas un changement de DA dont elle ignore l'intention, **elle n'a rien touché :
  le fichier reste tel quel sur le SSD et la prod garde la version duotone**. Deux questions :
  est-ce une piste à garder, et si oui faut-il tenir la règle du duotone pour les montages de
  marque (chapitre 2 de DA-TPRACING.md) et le poids d'un décor passé sous un voile marine de
  55 à 62 % ?

- 2026-08-11 (routine, AXE B : audit, dimension **cohérence de la DA page par page**, la seule
  dimension de la rotation jamais traitée en tant que telle ; 10/08 était un jour C et 09/08 un
  jour A) : **le seul endroit du site que le navigateur dessinait encore.** Méthode : les 5 pages
  capturées et REGARDÉES en desktop 1280 (9 vues sur l'accueil, 6 sur pilote, le reste selon la
  hauteur) et en mobile 390, puis inventaire mesuré du vocabulaire maison page par page (pastilles,
  mots géants, emblèmes filigranes, damiers, biseaux, filets or, diagonales, ratio des surfaces
  marine/or/clair), puis comparaison des styles calculés des composants partagés d'une page à
  l'autre. **DEUX DÉFAUTS RÉELS, corrigés le jour même.** (1) La seule liste de contenu du site,
  les trois lignes de l'éditeur dans les mentions légales, sortait en **puce ronde grise du
  user-agent** : le dernier élément graphique hors charte du site, très visible en mobile sous des
  titres Korataki à filet or. Remplacée par le carré biseauté or, posé en règle globale `main ul`
  dans styles.css et non sur la seule page légale, pour que la puce du navigateur ne puisse pas
  revenir par un bloc futur (même logique que la coupe Bebas unique du 09/08) ; `role="list"`
  ajouté car `list-style: none` fait perdre le rôle liste sous Safari/VoiceOver. Le premier jet ne
  coupait qu'un coin : les sept `clip-path` du site en coupent DEUX (haut-droit et bas-gauche),
  géométrie reprise à l'identique. (2) La légende de la 3e photo d'héritage disait « Formule Ford
  1988 / la piste en héritage », soit **le h2 de sa propre section répété mot pour mot** dans le
  même écran, alors que les dix autres légendes du site suivent « sujet / lieu année » ; c'est le
  défaut que Thomas a pointé le 09/08 sur les surtitres, transposé à une légende. Passée à « le
  passage en voiture », information déjà portée par le paragraphe voisin. **Une règle FAUSSE de
  DA-TPRACING.md débusquée, la deuxième en deux jours** (après celle des photos le 10/08) : le
  chapitre 2 revendiquait des « chevrons de vitesse » comme vocabulaire en production, or il y en a
  zéro dans le CSS, les 5 pages et le JS. La fiche décrivait une intention, pas le site : corrigée.
  **Six pistes réfutées avec motif** (détail au-dessus, section « Constats de l'audit du 11/08 »),
  dont la bande claire du teaser pilote qui n'est pas un artefact mais un marquage au sol réel,
  vérifié par zoom sur le fichier source. **Vérifs :** 5 pages × 6 largeurs (320 / 375 / 414 / 768 /
  1280 / 1680) = 30 mesures, **0 débordement** (rect de chaque élément contre le viewport, décor
  exclu par `closest()`, le `scrollWidth` étant masqué par `overflow-x: clip` depuis le 27/07),
  **0 ratio d'image faux**, **0 erreur console et 0 image cassée sur les 5 pages**, signe de liste
  mesuré à 9×9 px en #D49726 avec clip actif et présent sur la seule page qui a une liste. Captures
  desktop et mobile relues après correction. En ligne.
  RAPPEL GROUPÉ DES QUESTIONS OUVERTES (le précédent datait du 27/07, donc 1 par semaine maximum
  respecté) : (a) **contraste de l'or #D49726 sur fond clair**, 2,38:1 pour les petits labels Bebas,
  posée le 15/07 et toujours sans réponse ; la reco reste l'or foncé #8F661A pour ces textes-là
  seulement, rien ne sera appliqué sans accord (le `contrast-color()` de 2026 ne répond pas à la
  question, il ne rend que du noir ou du blanc) ; (b) contenus qui débloqueraient 7 idées déjà
  conçues : calendrier et résultats de la saison, paliers de partenariat chiffrés, citations de
  partenaires, un scan de la signature de Thomas, choix des casques et karts pour un hall of fame,
  anecdotes pour un pilote.html en deux actes ; (c) validation de principe pour la frise « ils ont
  commencé en kart » (faits publics, aucune photo) ; (d) suites de l'élagage du 09/08 : « En piste »
  a disparu du site comme phrase autonome, et contact.html comme mentions-legales.html n'ont plus
  aucune pastille damier ; (e) la grande case blanche du poster vidéo dans la galerie marine
  (constat du jour) ; (f) garder les DEUX propriétés Search Console (compte asso et compte perso)
  ou n'en garder qu'une et ajouter l'autre compte en utilisateur.

- 2026-08-10 (routine, AXE C : veille par captures, dernière veille le 03/08 donc la semaine en
  réclamait une ; 09/08 était un jour A) : **6 sites regardés sur des angles neufs, et un défaut de
  finition trouvé grâce à eux, corrigé le jour même.** Sites : goodwood.com/motorsport (héritage),
  jotasport.com (endurance), m-sport.co.uk (rallye), baltic-watches.com (marque forte hors sport auto,
  petit catalogue), birelart.com (karting industriel), petrolicious.com (édition patrimoine) ; plus
  noth.in (Awwwards SOTD) non capturable. Chaque site ouvert dans le Chrome connecté, haut de page +
  section de contenu, captures relues avant d'écrire quoi que ce soit ; le code n'a été lu qu'ensuite.
  **CE QUE LES CAPTURES ONT CHANGÉ :** en revenant sur l'accueil après une heure passée à regarder
  comment Goodwood et Baltic gèrent le vide, la jonction bande de partenaires → bandeau CTA saute aux
  yeux. Mesure : `.trust-band` finit à la ligne exacte où commence `.part-cta`, **gap = 0 px**, alors
  que `.trust` s'ouvre lui-même sur 66 px et que `.part-grille` respire de 40 px. Résultat visible :
  les tuiles blanches des logos paraissent COUPÉES par l'aplat marine, on ne voit jamais leur bord bas.
  Corrigé : `.part-cta` passe de `margin: 0 auto` à `margin: 66px auto 0`, soit le pas de la section
  elle-même, pas une valeur inventée. **Vérifs :** harnais de jonctions (tous les blocs frères des
  5 pages, écart < 12 px signalé) → seul l'accueil avait un cas, les paires « chiffre géant + label »
  à 8 px sont voulues ; après correction, 5 pages × 6 largeurs (320 / 375 / 414 / 768 / 1280 / 1680)
  = 0 débordement, gap mesuré à 66 px aux six largeurs ; 0 erreur JS, 0 image cassée (le seul `img`
  vide est `.lb-img`, la lightbox tant qu'aucune photo n'est ouverte) ; captures desktop et mobile 375
  REGARDÉES, les tuiles montrent enfin leur bord bas. En ligne.
  **FAUSSE PISTE ÉCARTÉE, à ne pas rouvrir :** la photo `feed-racing.webp` de la carte « Automobile »
  est la plus saturée du site (0,37 de saturation moyenne, 65 % de ses pixels dans le vert de l'herbe,
  contre 0,07 à 0,23 pour les photos de galerie). Tentation de l'étalonner en duotone au nom de la
  ligne de DA « photos étalonnées split-tone ». Vérification faite avant d'agir : les photos de galerie
  ne sont PAS étalonnées non plus (galerie-trois-karts sort ses jaunes et ses oranges naturels), donc la
  règle réelle du site est à deux régimes, reportage quasi naturel, montages de marque en duotone. La
  ligne de DA était mal écrite : c'est ELLE qui est corrigée, pas la photo.
  **DA-TPRACING.md enrichi de trois entrées** : le vide comme matière (avec le chiffre du pas vertical),
  les deux régimes photo, et la forme exacte du surtitre qui aurait le droit de revenir un jour.
  **Rig :** dans un onglet non visible, aucun `reveal` ne se déclenche et les sites externes paraissent
  vides. Recette qui débloque tout, y compris sur un site tiers : injecter
  `*{opacity:1;visibility:visible;transform:none;transition:none;animation:none}` avant la capture
  (elle fait aussi réapparaître les bandeaux de consentement, qu'il faut alors masquer avant de
  screenshoter). Chrome headless reste inutilisable sur les sites lourds (deux captures parties en
  timeout de plusieurs minutes) ; `resize_window` du Chrome connecté redimensionne la fenêtre sans
  changer `innerWidth` du contenu (1200 px quoi qu'il arrive) → les mesures mobiles passent par le
  Browser pane en preset mobile ou par des iframes à largeur explicite.

- 2026-08-09 bis (demande directe de Thomas, dans la foulée) : **11 surtitres sur 17 supprimés.**
  Sa remarque : « enlève ceux qui sont inutiles, par exemple "Ils nous soutiennent" alors que le
  titre juste après c'est "Ils nous font confiance", la plupart font trop robotiques ». Son exemple
  en cachait dix autres. Méthode : les 17 surtitres passés à trois lectures indépendantes
  (redondance pure, voix de marque, fonction réelle) puis à trois contradicteurs chargés de
  défendre le maintien (rendu graphique, usage, sur-zèle), enfin arbitrage. Les affirmations qui
  portaient une décision ont été revérifiées à la main dans le code avant d'agir.
  **RÈGLE RETENUE, vérifiable :** un surtitre ne reste que s'il porte une information que le titre
  ne PEUT pas porter, s'il est le seul mot d'arrivée d'une ancre réellement cliquée, ou s'il est le
  seul en-tête d'un bloc sans titre. Partout ailleurs la section s'ouvre sur son titre.
  **SUPPRIMÉS (11)** : accueil « Qui sommes nous », « Nous soutenir », « Ils nous soutiennent »,
  « Dans les médias », « En piste », « Le pilote », « Contact » ; pilote « Suivre le parcours » ;
  contact « Contact » ; mentions « Informations légales » ; 404 « Erreur 404 ».
  **GARDÉS (6)** : « Association de sport automobile » (seule ligne qui dit ce qu'est TPRacing, le
  h1 étant une métaphore) ; « La trajectoire » et « Le parcours » (cibles d'ancres réellement
  cliquées, 5 liens et 1 lien, et le mot ne survit pas dans le titre) ; « Pilote / Co-fondateur »
  (seule mention VISIBLE de « co-fondateur » sur la page) ; « En attendant » (transition parlée qui
  justifie un jeu sur une page d'erreur, aucun gabarit ne livre ça) ; « Sur Instagram » (intouchable,
  domaine de la routine maj-feed-insta-site).
  **VÉRIFICATIONS D'ANCRES faites avant de trancher** : #presse, #galerie, #contact et #instagram
  ont ZÉRO lien entrant dans tout le site, leur surtitre ne confirmait donc aucune arrivée ;
  #trajectoire en a 5 et #parcours 1, d'où les deux maintiens.
  **DÉFAUT RÉEL DÉBUSQUÉ AU PASSAGE** : `.contact-tete` et `.legal-tete` ne sont pas des
  `.section-marine`, leur emblème filigrane héritait donc de `rgba(30,38,53,.08)`, soit du marine à
  8 % POSÉ SUR DU MARINE : il était invisible depuis toujours. Sans surtitre ces deux en-têtes
  seraient devenus des dégradés plats, l'interdit numéro un de la DA. Ils reçoivent la teinte claire
  des fonds sombres (`rgba(246,247,252,.05)`) et l'emblème apparaît enfin, vérifié en capture.
  **MÉNAGE** : règles devenues mortes retirées (`.trust-tete .kicker`, `.hero-404 .kicker`), et
  `data-d="1"` retiré des h2 de presse et galerie qui traînaient 120 ms de retard derrière un
  surtitre disparu.
  **UN ARBITRAGE PRIS CONTRE LA SYNTHÈSE** : elle proposait de renommer « Suivre le parcours » en
  « Les réseaux » au motif que le bloc n'a aucun titre. Vérification faite, le paragraphe juste
  dessous finit déjà par « sur tous les réseaux » et les six liens s'appellent Instagram, TikTok,
  YouTube, Twitch, LinkedIn, Facebook : le label aurait été la troisième fois que la même idée
  s'écrivait dans la même rangée, et une deuxième pastille à moins d'un écran de « Sur Instagram ».
  Supprimé, donc, ce qui est plus fidèle à la demande.
  **VÉRIFIÉ** : 5 pages x 5 largeurs (320 à 1680), 0 débordement, 0 erreur JS, aucun titre resté
  invisible faute de reveal ; captures des 8 sections touchées REGARDÉES en desktop et en mobile.
  **À DIRE À THOMAS** : « En piste » disparaît du site comme phrase autonome alors que c'est du
  vocabulaire maison, à confirmer à l'œil ; et contact.html comme mentions-legales.html n'ont plus
  de pastille damier du tout, ce qui ne tient que grâce au correctif d'emblème ci-dessus.

- 2026-08-09 (routine, AXE A : AMÉLIORER, demande directe de Thomas) : **les labels Bebas passent
  de la coupe Middle à la coupe BOLD sur tout le site.** L'entrée « PRIORITÉ ABSOLUE » du 08/08
  n'était présente que dans la copie du T7 et n'avait jamais été poussée (le run du 08/08 travaillait
  depuis un clone du scratchpad, T7 non monté) : elle a été récupérée dans le diff local avant le
  `git pull`, d'où le traitement aujourd'hui. Rappel de méthode : **toujours regarder le diff local
  du T7 avant de le synchroniser**, une demande de Thomas peut y dormir.
  **CE QUI A CHANGÉ.** `bebas_bold.ttf` (« TPRacing - SPONSORS/Offre 2027-2028 (sources)/ », nom
  interne « Bebas Neue Pro ») converti en woff2 sous-ensemble latin par fonttools :
  **13,4 Ko contre 32,4 Ko pour la Middle**, couverture vérifiée caractère par caractère contre le
  contenu réel des 5 pages (les 3 seuls signes absents, des pictogrammes, manquaient déjà à la
  Middle : zéro régression). La Middle a été **retirée du dépôt** : le site ne déclare plus qu'UNE
  graisse de Bebas, si bien qu'un label laissé sans `font-weight` tombe forcément sur la Bold et
  qu'aucun recoin ne peut rester fin. Bilan de poids : **-19 Ko** malgré l'ajout.
  Les 5 `<link rel=preload>` pointaient sur l'ancien fichier et ont été repointés (sans ça, un
  préchargement en 404 et la police servie en retard). `font-weight: 700` posé explicitement sur les
  règles de label, et les deux `font-weight: 400` qui bridaient `<strong>`/`<b>` (`.part-cta strong`,
  `.depart .devise b`) supprimés : ils n'existaient que faute de coupe grasse.
  **INTERLETTRAGE.** Consigne de Thomas : garder le tracking large (c'est l'identité) mais avec de la
  matière. Il est resserré d'environ 12 %, le même ratio que le dossier sponsoring qui vient de faire
  la bascule (Bold 2,8 au lieu de Middle 3,2) : kicker .34 -> .30em, marquee .22 -> .20em, bande
  origines et légende de lightbox .16 -> .145em, presse .15 -> .135em, disciplines et badges de
  parcours .16 -> .145em, boutons .12 -> .11em, labels du jeu 404 .14 -> .13em.
  **UN DÉFAUT ATTRAPÉ EN VÉRIFICATION** : la Bold est plus large, et à 320 px le plus long kicker
  (« Association de sport automobile ») réclamait 259 px pour 254 px utiles, donc passait sur 2 lignes.
  Mesuré au lieu d'être supposé, corrigé par un palier `@media (max-width: 360px)` qui ramène le
  kicker à .16em : dès 375 px la ligne tient avec le tracking large. Contrôlé à 320 / 360 / 361 / 375 / 390.
  **VÉRIFICATIONS** : 5 pages x 6 largeurs (320 à 1680) = 0 débordement (contrôle par rect de chaque
  élément, `overflow-x: clip` masquant `scrollWidth`), 0 erreur JS ; graisse calculée relevée sur
  160 labels = 700 partout, une seule police Bebas chargée (`Bebas Neue Pro:700`) ; l'ancien fichier
  répond bien 404 et le nouveau 200 ; captures desktop 1280 et mobile 390/320 des 5 pages REGARDÉES.
  **LES CARTES OG NE SONT PAS TOUCHÉES, ET C'EST DÉLIBÉRÉ** : la Middle y est cuite en dur (kicker et
  ligne d'url des 3 cartes). Les scripts de génération n'existent plus ; repeindre le texte sur de la
  photo risquait un artefact visible sur la vitrine sociale, et tout reconstruire aurait fait dériver
  l'étalonnage des 3 cartes qui doivent rester une famille. Item dédié ajouté au backlog avec les
  sources et la recette, à faire d'un bloc.
  ⚠️ Rig : le pane est resté `visibilityState: hidden` avec `innerWidth: 0` toute la session (seules
  les iframes à largeur explicite mesurent juste). **Piège neuf : une page-cadre de capture servie sur
  un AUTRE port que le site est cross-origin, donc `contentDocument` est inaccessible et toute
  l'injection (neutralisation des reveals, sortie d'intro) échoue EN SILENCE** ; la capture paraît
  simplement vide et on croit à un bug de rendu. Il faut servir le cadre depuis le site lui-même.
  Deuxième piège : donner à l'iframe une hauteur énorme pour « tout voir » étire les sections en
  `100vh` (hero de 9000 px) ; garder la hauteur réelle et scroller l'iframe. Et pour contourner le
  clamp de `--window-size` en dessous de ~500 px, capturer une iframe de 390 px DANS une fenêtre large.

- 2026-08-08 (routine, AXE B : CORRIGER, dimension PERFORMANCE / POIDS RÉELS, commit 05a72f1) :
  T7 non monté, travail sur clone GitHub dans le scratchpad. Rotation des dimensions : liens 25/07,
  perf 27/07, accessibilité 02/08, qualité visuelle 04/08, SEO technique 06/08, perf à nouveau ce jour
  pour solder les 6 constats que l'audit SEO avait renvoyés à « un jour de dimension adaptée ».
  **D'ABORD UN INCIDENT DE DÉPLOIEMENT À DÉBLOQUER** : le build de GitHub Pages était resté coincé en
  `building` (durée 0) depuis le 06/08 18 h 50, séquelle de la panne GitHub de ce jour-là. Conséquence
  concrète : **la production servait encore la version du 05/08 et aucun des 10 correctifs SEO du 06/08
  n'était en ligne** (vérifié en comparant la prod au dépôt : liens `index.html` résiduels, ancienne
  description de 176 caractères). GitHub était repassé « All Systems Operational », mais une demande de
  build par l'API a été absorbée par le build fantôme ; c'est un **push** qui a relancé la machine.
  Les deux builds sont repartis `built` et la prod a rattrapé son retard. Leçon : un `git push` réussi ne
  prouve pas une mise en ligne, il faut lire `gh api .../pages/builds` ET comparer un marqueur de contenu.
  **LE DÉFAUT LE PLUS GRAVE DU JOUR N'ÉTAIT PAS UN POIDS.** La vidéo de la galerie était encodée en
  **H.264 High 4:4:4 Predictive** (`avc1.F40028`, `yuvj444p`) : un profil qui sort du socle web, qu'aucun
  décodeur matériel de téléphone ne prend en charge (le support H.264 d'Apple s'arrête au profil High en
  4:2:0). Elle est passée en 4:2:0 High, `avc1.640028`, `moov` avant `mdat` conservé.
  **CE QUI A ÉTÉ CORRIGÉ, chiffres mesurés (accueil complet, visiteur qui déroule tout)** :
  9 150 Ko -> 4 227 Ko en desktop (**-54 %**) et -> 1 758 Ko en mobile (**-81 %**).
  (1) vidéo 8,47 -> 3,90 Mo en 1280x720 CRF 28, plus une source **854x480 / 1,49 Mo** pour les écrans
  ≤ 620 px ; (2) logos de nav 940x405 -> 376x162, logo du pied 585x502 -> 140x120, sur les 5 pages ;
  (3) emblème 3D du hero 1561x1106 -> 780x553 (36 -> 21,9 Ko) alors qu'il est préchargé en
  `fetchpriority="high"` : c'est le chemin du LCP ; (4) 18 logos partenaires ramenés dans 308x186,
  249,3 -> 103,4 Ko ; (5) collage décoratif 2400 -> 1800 px, 126,7 -> 74,6 Ko ; (6) `sizes` des photos
  d'héritage 1987 et 1988 corrigé ; (7) Korataki 400 retirée du dépôt.
  **MÉTHODE, ce qui a évité deux erreurs** : le calibre a été mesuré page par page dans des iframes à
  largeur explicite (8 largeurs), jamais déduit du CSS : c'est comme ça qu'on a vu que les logos de marque
  étaient **4,8× trop grands sur les 5 pages** alors que le constat de départ ne parlait que de format, et
  que `heritage-1980` (521 px affichés, pleine largeur de son conteneur) n'avait au contraire **rien** à
  corriger, contrairement à 1987 et 1988 (249 px, demi-colonne) qui partageaient le même `sizes`.
  Les courbes de largeur ont été relevées sur 13 paliers pour écrire des `sizes` justes à chaque palier
  (et non un seul chiffre moyen faux partout) : les deux photos passent enfin sur la variante 760w.
  **DEUX FAUSSES PISTES ÉCARTÉES, à ne pas « corriger » un autre jour** : le collage n'était pas
  surdimensionné (2400 px = le DPR2 d'une bande pleine largeur) : on a baissé sa qualité sous son scrim
  plutôt que d'ajouter un différé JS ; et convertir les 4 logos PNG en AVIF/WebP aurait été le mauvais
  levier (le gain était le calibre) tout en fragilisant le swap clair/sombre de la nav, son nom accessible
  et le morph View Transition. `logo-couleur-degrade.png` a même été **laissé intact** : la version réduite
  pesait PLUS que l'originale (réduire un dégradé crée plus de couleurs que la baisse de pixels n'en
  économise) et ce fichier sert de `logo` au JSON-LD.
  **VÉRIFICATIONS** : rendu identique au pixel après redimensionnement (nav 97,5x42 / 78,9x34 / 69,6x30,
  pied 60,7x52, emblème 381x270, mêmes valeurs qu'avant), 0 débordement sur 5 pages x 8 largeurs
  (320 -> 1680), 0 ratio déformé, console vide, 5 pages en 200, captures visuelles du hero, de la bande
  partenaires, de la galerie et du pied. Écart visuel mesuré sur chaque image retouchée : 0,09 à 0,79
  sur 255 en moyenne, soit invisible.
  ⚠️ **Pièges de rig confirmés ou nouveaux.** (a) Le pane est resté `visibilityState: hidden` avec
  `innerWidth: 0` toute la session : seules les iframes à largeur explicite mesurent juste, et les captures
  fiables passent par Chrome headless sur une page-cadre. (b) **Le cache d'images du pane a fait croire
  que rien n'avait changé** : `naturalWidth` renvoyait encore 940x405 après remplacement des fichiers →
  toujours faire `fetch(url, {cache:'reload'})` sur chaque fichier remplacé AVANT de mesurer. (c) Les
  images `loading="lazy"` ne se chargent JAMAIS dans une iframe hors écran (l'IntersectionObserver remonte
  au viewport de premier niveau) : il faut les repasser en eager pour les mesurer, et `img.decode()` ne
  résout jamais sur une image non chargée : sonder `complete` avec une borne, pas `await decode()`.
  (d) En zsh, `scale=$W:$H:flags=lanczos` est mangé par l'expansion (`720ags`) : accolader `${H}`.
  (e) Le premier relevé du poids d'un encodage ffmpeg lu pendant l'écriture est faux (0,25 Mo au lieu de
  2,25) : attendre la fin du process avant de comparer des tailles.
  ⚠️ **`media` sur un `<source>` de `<video>` : vérifié, pas supposé.** Un premier relevé le donnait
  ignoré (fichier mobile choisi à 700 px de large) ; un test isolé sur 10 largeurs a montré que la sélection
  est en réalité exacte à la frontière 620/621 et que le premier relevé était un artefact du harnais. Le
  markup a malgré tout été écrit **desktop en premier** avec `min-width`, et la source mobile en repli sans
  `media` : un navigateur qui ignorerait l'attribut retombe ainsi sur la version NETTE (qualité préservée,
  économie perdue) plutôt que d'imposer le fichier léger à un grand écran.
  **RESTE À FAIRE, hors de cette routine** : les 3 vignettes du feed Instagram sont servies 2,46× trop
  grandes (720 px pour 146 px affichés, ~250 Ko à gagner), reporté au backlog pour `maj-feed-insta-site`,
  la section « Les derniers posts » étant interdite ici.

- 2026-08-06 (routine, AXE B : CORRIGER, dimension SEO TECHNIQUE + résultats Google réels, commit ec9dc99) :
  T7 non monté, travail sur clone GitHub dans le scratchpad. Dimension jamais auditée à fond jusqu'ici
  (rotation : liens 25/07, perf 27/07, accessibilité 02/08, qualité visuelle 04/08).
  **CE QUI EST SAIN, mesuré en production** : les 5 pages, le sitemap, robots.txt et llms.txt répondent 200 ;
  Googlebot reçoit bien la page complète ; compression gzip active ; aucun `X-Robots-Tag` bloquant ;
  1 seul h1 par page, aucun niveau de titre sauté, aucun title ni description en double ; canonical juste
  partout ; `noindex, follow` sur la 404 seulement ; 8 blocs JSON-LD valides ; sitemap sans BOM, XML valide,
  servi en `application/xml` y compris à Googlebot ; les 3 cartes de partage font bien 1200x630.
  **RÉSULTATS GOOGLE RÉELS (Chrome connecté, google.fr)** : `site:tpracing.github.io` renvoie 2 pages
  (accueil + pilote). Le site est **1er sur « TPRacing Thomas Papone »** et **1er sur « Thomas Papone pilote
  karting »** (devant LinkedIn, l'interview MyCitee, Le Progrès et la fiche kartcom.com). Search Console
  confirme : 2 pages dans l'index, 0 non indexée, aucun problème depuis 90 jours. **MAIS contact.html et
  mentions-legales.html ne sont toujours pas découvertes** (créées les 17 et 19/07) et l'entrée sitemap reste
  en « Impossible de récupérer le sitemap » (dernière lecture le 4 août, 0 page découverte) alors que le
  fichier est irréprochable octet par octet. Diagnostic inchangé depuis le 17/07 : bug connu des propriétés
  récentes en \*.github.io. Le titre affiché par Google pour pilote.html contient encore un tiret cadratin,
  supprimé du site le 18/07 : la page n'a donc pas été réexplorée depuis. Rien à corriger côté site.
  **CE QUI A ÉTÉ CORRIGÉ AUJOURD'HUI** :
  1. **Liens internes alignés sur l'URL canonique** : tous les liens vers l'accueil pointaient `index.html`
     alors que la canonique est `/` (24 liens sur les 5 pages). Passés en `./` et `/` sur la 404. Un moteur
     voyait deux adresses pour une seule page.
  2. **Graphe de données structurées relié** : le fondateur déclaré sur l'accueil est maintenant la MÊME
     entité que la Person de la page pilote (`@id` partagé), Patrice a un identifiant stable, la page pilote
     reçoit une entité `ProfilePage` (elle n'avait aucune entité de page, contrairement à contact et mentions),
     `primaryImageOfPage` passe en `ImageObject` (schema.org n'attend pas une chaîne), le `jobTitle` est
     harmonisé sur les deux pages (sinon deux valeurs contradictoires sur le même identifiant) et la
     convention de fragment devient `#page` partout.
  3. **Descriptions raccourcies** : accueil 176 et pilote 177 caractères, donc coupées par Google. Ramenées
     sous 155, sens conservé.
  4. **`twitter:image:alt`** ajouté sur les 4 pages indexables (l'alt existait en Open Graph seulement).
  5. **404 partageable** : elle n'avait aucune balise de partage, un lien cassé envoyé à quelqu'un
     n'affichait rien. Carte de marque ajoutée, la page reste `noindex`.
  6. **CTA de fin de section partenaires** : « Contacter l'association » quittait le site vers LinkedIn alors
     que contact.html existe depuis le 19/07. Il pointe désormais vers la page contact. Effet secondaire utile :
     la page contact, pas encore indexée, reçoit enfin un lien depuis la section commerciale.
  7. **Contradiction de chronologie** sur pilote.html : le bloc final disait « avant le passage en voiture »
     alors que la même page et l'accueil disent que le passage en monoplace est FAIT (école FEED, 2024).
     Reformulé en « avant l'entrée en championnat », avec les mots déjà employés plus haut. À revoir si tu
     préfères une autre formule.
  8. **Page confidentialité rendue exacte** : elle affirmait « aucun cookie ni aucun autre traceur sur votre
     appareil » alors que le site écrit deux choses dans le navigateur (l'intro déjà vue, en mémoire de session,
     et le meilleur temps du test de réflexes de la 404). Le « aucun cookie » est conservé et précisé
     (« ni traceur publicitaire ou de mesure d'audience »), et un paragraphe factuel décrit les deux
     informations locales. Rien n'est collecté ni transmis, la promesse du site tient toujours.
  9. **robots.txt** : les deux documents de travail publiés avec le dépôt (AMELIORATIONS.md et le mode d'emploi)
     sont exclus de l'exploration. Ils n'ont pas vocation à sortir dans les résultats.
  10. **Mode d'emploi renommé et remis à jour** : le fichier s'appelait « LISEZ-MOI [cadratin] Comment modifier
     le site.md », avec un tiret cadratin DANS le nom (URL en %E2%80%94) et 9 dans le texte. Devenu `LISEZ-MOI.md`,
     sans caractère interdit, et remis à jour (5 pages et non 2, dépôt sur le T7, Search Console déjà validée
     avec les 2 fichiers à ne jamais supprimer, routines quotidiennes).
  **MÉTHODE** : audit en 6 dimensions par agents (schema.org, métas, régression du diff, indexabilité, contenu,
  technique) puis contre-vérification adversariale de chaque constat, 48 constats bruts, 4 confirmés,
  44 réfutés ou écartés. Constats justement réfutés, à ne pas « corriger » un autre jour : le lien du partenaire
  SMD vers hexagone-motors.com (SMD appartient au groupe Hexagone Motors), le h1 « Le volant se transmet » qui
  ne contient pas de mot-clé (accroche validée par Thomas), le lastmod du sitemap qui diffère de la date de mise
  à jour affichée sur la page légale (deux dates de nature différente), l'absence d'og:url sur la 404.
  **VÉRIFS** : 5 pages x 1280/375/320 px, 0 débordement hors décor, 0 ratio d'image faux, 0 titre empilé,
  0 erreur console, tous les liens et ressources internes existants, JSON-LD reparsé, sitemap revalidé,
  captures de contrôle du bandeau partenaires et de la section confidentialité, puis contrôle en production.
  **QUESTIONS EN ATTENTE (rappel groupé)** : (a) contraste de l'or sur fond clair, la reco du 15/07 reste
  #8F661A pour les petits textes sur fond clair, rien n'est appliqué sans ton accord ; (b) Search Console :
  garder les 2 propriétés (compte asso + compte perso) ou n'en garder qu'une et ajouter l'autre compte en
  utilisateur ; (c) les métas des cartes disciplines n'apparaissent qu'au survol, donc invisibles au clavier
  seul sur desktop ; (d) le backlog reste bloqué sur tes contenus : palmarès, calendrier et résultats, paliers
  de partenariat, citations de partenaires, scan de ta signature, casques et machines, anecdotes pour la page
  pilote.
  **MISE EN LIGNE DIFFÉRÉE, ET CE N'EST PAS LE SITE** : GitHub Pages est en panne majeure depuis 15h22 UTC
  ce 6 août (githubstatus.com, Actions et Pages en « major outage »). Les commits sont bien poussés sur main,
  mais les builds échouent ou restent bloqués côté GitHub. Le site en ligne continue de servir la version
  du 5 août, intacte : aucune page cassée. Le déploiement se fera tout seul au rétablissement du service ;
  si demain la version en ligne n'a toujours pas les correctifs, relancer un build (un commit vide suffit).

- 2026-08-05 (routine, AXE A : AMÉLIORER, chantier View Transitions, commit 902e67f) : T7 non monté, travail
  sur clone GitHub dans le scratchpad. Les deux pièces VT restantes du backlog faites ensemble :
  (1) **Morph galerie -> lightbox (same-document)** : au clic, la photo de la grille GRANDIT jusqu'à sa place
  dans la lightbox, et revient s'y poser à la fermeture, y compris sur la photo COURANTE si on a navigué aux
  flèches entre-temps. Technique : view-transition-name posé dynamiquement sur la photo cliquée (capture
  « avant »), retiré dans le callback de startViewTransition pour que seule .lb-img porte le nom dans la
  capture « après » (un nom dupliqué = transition avortée) ; classe html.vt-lb qui NEUTRALISE le volet
  ::view-transition-old/new(root) du cross-document pendant le morph (sinon ouvrir la lightbox déclenchait
  le volet de page !) ; classe .vt-net qui coupe les fondus CSS de la lightbox (l'état capturé doit être
  l'état final, pas le début d'une transition) ; object-fit: cover sur les pseudos old/new (ratios cover
  grille vs contain lightbox) ; attente plafonnée img.decode() 350 ms dans le callback (pleine taille pas
  encore décodée = morph vers une image vide). Sans startViewTransition ou en mouvement réduit : fondus
  d'avant, inchangés (vérifié : 0 appel VT sur ce chemin).
  (2) **Volet directionnel cross-document** : snippet head sur les 5 pages ; pageswap/pagereveal comparent le
  rang des pages (index 0 / pilote 1 / contact 2 / mentions 3, autre 9) et ajoutent le type « retour » quand
  on remonte -> :root:active-view-transition-type(retour) joue vt-entree-retour, le miroir exact du volet.
  Règles CSS ISOLÉES exprès : une pseudo-classe inconnue invalide toute la liste de sélecteurs qui la
  contient (l'inclure dans la liste reduced-motion existante aurait REDONNÉ les animations aux utilisateurs
  en mouvement réduit sur Firefox/vieux Safari).
  **VÉRIFS** : code livré testé tel quel (snippet extrait du DOM, exécuté avec location/navigation factices) :
  10 scénarios de direction corrects, y compris racine vs index.html, 404 et événement sans viewTransition ;
  morph prouvé par instrumentation (1 appel VT par ouverture/fermeture, noms posés/retirés au bon moment sur
  la bonne photo, zéro classe résiduelle) ; audit 5 pages x 1280/375 : 0 débordement réel au rect, 0 ratio
  faux, 0 erreur console ; prod contrôlée après déploiement. Sitemap lastmod -> 05/08 (les 5 pages changent).
  ⚠️ Rig : pane visibilityState:hidden toute la session -> les animations VT sont SAUTÉES (le nom ne vit
  qu'une frame, une sonde à 40 ms le rate : utiliser un MutationObserver) et le cross-document ne crée PAS
  de viewTransition dans un onglet caché (e.viewTransition null, garde-fou vérifié) ; l'attribut class d'un
  élément SVG est un SVGAnimatedString, pas une chaîne -> les filtres d'exclusion d'audit par regex sur
  className laissent passer les use .embleme-fond (faux positifs de débordement, décor voulu).
  Choix assumé du jour : les popovers partenaires ancrés (2x au backlog) restent en attente : intercaler une
  carte entre le clic et le site du partenaire ajoute de la friction sur des liens qui marchent, et l'info
  (nom) est déjà dans alt/aria-label ; à retenter le jour où il y aura un vrai contenu de carte (statut,
  citation) validé par Thomas.

- 2026-08-04 (routine, AXE B : CORRIGER, dimension auditée = QUALITÉ VISUELLE / BORDS D'IMAGES) : T7 monté,
  travail sur le dépôt du SSD. Première passe de la dimension « qualité visuelle par captures zoomées des
  bords » : toutes les images publiées (photos de l'accueil et du pilote, cartes OG, 18 logos partenaires,
  vignettes Insta en lecture seule) passées d'abord au scan de luminance des bords (détection de suites de
  colonnes/lignes sombres), puis contrôle À L'ŒIL par planches-contact : vue entière + les 4 bords zoomés x3
  + les 4 coins, pour chaque fichier suspect.
  **TROIS DÉFAUTS RÉELS, TOUS CORRIGÉS LE JOUR MÊME (commit 39a129a)** :
  (1) **heritage-1980 (« Le Mans 1980 / l'époque Papone »)** : le fichier publié contenait les BANDES NOIRES
  du cache de la diapositive d'origine (165 px à gauche, 200 px à droite sur 1200), bien visibles sur la page
  puisque l'affichage 16:9 en object-fit: cover conservait toute la largeur. Remasterisée DEPUIS LA DIAPO
  ORIGINALE du T7 (1980_Le_Mans (6).jpg, 5728x3824) : fenêtre 16:9 calée sur le ratio d'affichage réel de la
  figure (plus aucun pixel caché), les deux visages et la roue tenue entiers, plus aucune bande. Vérifié au
  préalable que le fichier en ligne n'était PAS étalonné (LUT quasi-identité mesurée entre original et
  publié) : la photo d'époque reste donc brute, comme ses deux voisines de section.
  (2) **partenaires-stickers (« Vos couleurs en piste / Valence 2022 »)** : bandes résiduelles du cadre
  incrusté Thierry Chomel sur LES DEUX bords (~25 px chacune, luminance ~28-31, sous le seuil de rognage 55
  du pipeline de 2021-2022 mais au-dessus du noir) : recadrée depuis le livrable étalonné, 1400 -> 1345 px.
  (3) **galerie-duel-324 (« Défense de la position / Valence 2022 »)** : même bande résiduelle à gauche
  (~25 px), recadrée 1400 -> 1374 px. Variantes -m et AVIF régénérées pour les trois, width/height et
  descripteurs srcset du markup mis à jour (la lightbox lit les mêmes chemins, rien à toucher).
  **SUSPECTS RÉFUTÉS après examen (rien à corriger)** : collage-origines (la cellule marine du damier cisaillé
  EST le design), logos hexagone-motors et lunatik (marques nativement sur aplat noir : c'est leur identité,
  pas un défaut de détourage), heritage-1987 et heritage-1988 (bords sombres = contenu photo : barrières,
  piste, carrosserie), galerie-soleil-2021 (ombre du kart au sol), pilote-simu et embleme-3d (fonds voulus),
  cartes OG (cadres dessinés voulus). Vignettes Insta : rien d'anormal, et domaine de la routine dédiée.
  **VÉRIFS** : les 12 fichiers de sortie re-scannés = 0 suite sombre résiduelle ; audit local index 1280 et
  375 = 0 débordement au rectangle, 0 ratio d'image faux, console vide ; captures des trois zones corrigées
  (héritage desktop + mobile, partenaires, galerie) ; prod contrôlée aux octets (content-length = tailles
  locales exactes) et markup en ligne vérifié (height 675, descripteur 1374w).
  ⚠️ Rig du jour : le workflow multi-agents d'inspection a calé (erreurs API en série, 6 agents sans
  progression) : repli en planches-contact inspectées inline, même méthode, mêmes preuves. Le cache
  d'images du pane survit au reload de l'iframe : forcer fetch(cache:'reload') sur CHAQUE fichier remplacé
  avant de conclure. Et dans un contexte srcset, naturalWidth rend des px CSS corrigés de densité (1200w
  affiché 500px -> naturalWidth 500), ne pas le lire comme la taille intrinsèque du fichier.

- 2026-08-03 (routine, AXE C : S'ADAPTER, veille tendances) : T7 non monté, travail sur clone GitHub dans le
  scratchpad. Veille menée sur des angles encore jamais couverts (filière karting, ingénierie issue de la F1,
  catégorie sport des sites primés, socle navigateur), chaque source ouverte avant citation. 6 idées neuves
  versées au backlog, 3 pistes écartées motivées, et une idée déjà au backlog IMPLÉMENTÉE le jour même.
  **FAIT : le 47 se remplit d'or au fil de la lecture.** Le mot géant en contour derrière la galerie de
  l'accueil et derrière le parcours de pilote.html se remplit progressivement d'un aplat or, de la gauche
  vers la droite, à mesure que la section défile : c'est le principe « contour contre plein » de la charte
  mis en mouvement, sur le seul élément qui mérite ce traitement, le numéro du pilote. Le mot « Presse » de
  l'accueil reste en contour : un seul mot rempli par page. Réalisation : dégradé plat en `background-clip: text`
  dont le `background-size` passe de 0 à 100 % sur une `animation-timeline: view()` — le texte reste du vrai
  texte dans le DOM, aucun JS, aucun octet ajouté, le contour existant continue d'être peint par-dessus.
  Aplat volontairement sous le seuil du décor, et calibré par fond après capture (or à 13 % sur les sections
  marine, 17 % sur fond clair, où l'or contraste beaucoup moins). Sans `animation-timeline` ou en
  `prefers-reduced-motion`, le mot reste exactement le contour d'aujourd'hui (vérifié : `animation: none`,
  remplissage figé à 0).
  **POURQUOI CETTE IDÉE, ET POURQUOI DOSÉE AINSI** : les deux sources de tendance de la journée convergent
  sur la typographie cinétique comme LE geste 2026 (elements.envato.com : « le texte surdimensionné devient
  élément de mise en page »), mais le bilan à six mois de StudioMeyer la classe parmi les tendances qui ont
  surpromis, à réserver au hero ou à une transition, pour trois raisons concrètes : gêne des lecteurs d'écran,
  lutte contre les robots d'indexation, décalages de mise en page qui abîment les Core Web Vitals. La version
  retenue ici échappe aux trois : le texte n'est ni découpé ni dupliqué, rien ne bouge en mise en page, seule
  une couleur de fond progresse.
  **VEILLE, CE QUI A ÉTÉ REGARDÉ** : socle navigateur (web.dev/baseline/2026 et le digest de mai) — anchor
  positioning est désormais Baseline et donné à 81,67 % par caniuse, ce qui fait passer les popovers partenaires
  du statut de pièce exotique à celui d'enrichissement raisonnable sous @supports ; `:open`, les requêtes de
  style de conteneur et `shape()` entrent aussi dans le socle et sont notés au backlog. Filière karting
  (hrtdriver.com, sodikart.com) : le premier affiche un bloc « Results by the numbers » dont les quatre
  compteurs sont à 0 pour la saison, contre-exemple utile ; le second ne publie aucun chiffre agrégé et prouve
  par le fil des résultats. Ingénierie issue de la F1 (williamsgptech.com, primé) : l'héritage y sert de socle
  de crédibilité en une ligne chiffrée (« 05 décennies ») et non d'anecdote, et un bloc « Why work with us »
  en quatre arguments précède l'appel à l'action — deux transpositions notées, la seconde en attente de
  l'accord de Thomas. Catégorie sport des sites primés relevée pour les prochaines veilles.
  **ÉLÉMENT DE RÉPONSE À UNE QUESTION EN ATTENTE** : la nouvelle fonction CSS `contrast-color()` (Baseline
  avril 2026) ne règle PAS la question du contraste de l'or sur fond clair : elle renvoie un noir ou un blanc
  de contraste, pas un or plus foncé. La recommandation du 15/07 (or foncé #8F661A réservé aux petits labels
  Bebas sur fond clair) reste la bonne réponse, toujours en attente de l'accord de Thomas.
  **VÉRIFS** : audit iframes 5 pages × 1280 et 375 px = 0 débordement au rectangle, 0 ratio d'image faux,
  0 erreur, largeur de document égale au viewport partout ; console vide ; captures headless du 47 à 0, 50 et
  100 % de remplissage sur les deux pages (le remplissage part bien de la gauche, le « 4 » plein et le « 7 »
  en contour à mi-course) ; comportement en `prefers-reduced-motion` vérifié au drapeau navigateur.
  ⚠️ Rig : le pane est resté `visibilityState: hidden` / `innerWidth: 0` toute la session ET l'extension Chrome
  connectée était injoignable, donc aucune des deux recettes habituelles de preuve d'une animation liée au
  scroll n'était disponible. Confirmé au passage, et à retenir : **`requestAnimationFrame` ne s'exécute PAS
  sous `--virtual-time-budget` en Chrome headless** (testé isolément : le `setTimeout` passe, le rAF non), ce
  qui explique pourquoi les timelines n'y suivent jamais un scroll programmatique. Preuve obtenue en deux
  temps à la place : l'objet ViewTimeline est bien attaché à l'animation et sa plage est lue par le moteur
  (`animation-timeline: view(), view()`, plage `entry 40% cover 75%`, progression calculée), et le rendu est
  contrôlé par captures en forçant le remplissage à des valeurs intermédiaires.

- 2026-08-02 (routine, AXE B : CORRIGER, dimension auditée = ACCESSIBILITÉ) : T7 non monté, travail sur clone
  GitHub dans le scratchpad. Faute d'axe-core hors ligne, harnais d'audit maison passé sur les 5 pages
  (contraste calculé fond réel compris, alt, hiérarchie de titres, landmarks, noms accessibles, ids et aria-*,
  tabindex, focusables dans un aria-hidden, cibles tactiles WCAG 2.5.8, débordements) à 320 / 360 / 375 / 390 /
  414 / 560 / 768 / 1024 / 1280 / 1680 px.
  **DÉFAUT PRINCIPAL, WCAG 1.4.10 (Reflow) : le site perdait du contenu sur petit écran, sans que rien ne le
  signale.** Depuis le passage de body en `overflow-x: clip` (27/07), un débordement horizontal n'est plus
  défilable mais CLIPPÉ : le contrôle habituel `scrollWidth > innerWidth` renvoie 0 alors que le contenu est
  bel et bien rogné, et les audits précédents concluaient « 0 débordement » à tort. Nouveau contrôle retenu :
  comparer le rectangle de CHAQUE élément au viewport. Quatre débordements réels, tous corrigés :
  (1) **nav des 5 pages** : sous ~372 px, logo + liens + bouton dépassaient et « Devenir partenaire » était
  coupé, y compris à 360 px (largeur Android très courante) ; palier `@media (max-width: 384px)` ajouté
  (logo 30 px, gouttière 9 px, libellés .82rem, bouton resserré) ; vérifié : à 320 px la barre s'arrête à
  309 px. (2) **galerie de l'accueil** : la piste de grille restait bloquée à 363 px à cause du plancher
  `min-width: auto` des cases, alors que la colonne ne fait que 330 px à 375 px et 282 px à 320 px : photos,
  brackets et légendes étaient rognés sur TOUT téléphone de 414 px ou moins (un quart de l'image perdu à
  320 px) ; corrigé par `.galerie > * { min-width: 0 }`. (3) **contact.html** : le bouton e-mail sortait de
  14 px à 320 px (palier boutons à libellé long ajouté). (4) **404** : le bloc de contenu héritait du même
  plancher de 363 px et sortait des deux côtés (`min-width: 0`), et le « 404 » géant sortait de l'ÉCRAN sous
  390 px (plancher du clamp 6rem → 4.8rem ; son débordement hors colonne de texte, lui, est voulu et conservé,
  il reprend la respiration du desktop).
  **AUTRE DÉFAUT RÉEL : `.btn-marine` n'était défini que dans la feuille inline de l'accueil**, alors que
  contact.html s'en sert pour ses deux boutons principaux (adresse e-mail et handle Instagram) : ils
  s'affichaient en texte nu, sans aplat ni biseau, depuis la création de la page le 19/07. Règle remontée dans
  styles.css (et retirée de l'accueil, qui ne l'utilise pas). Balayage systématique lancé dans la foulée
  (classes employées par page vs règles réellement atteignables) : aucun autre cas ; restent `.nouveau`,
  `.lb-actif`, `.h2-part`, `.txt`, sans effet et sans conséquence, héritées de la page jeu.html retirée le 25/07.
  **AUSSI CORRIGÉ** : cibles tactiles des liens de nav, 20 à 22 px de haut en mobile pour un minimum de 24
  (WCAG 2.5.8), passées à 25 px par un retrait haut ; **lightbox** dotée d'une région vivante
  (`aria-live="polite" aria-atomic`) sur la scène, car au clavier le focus reste sur les flèches et changer
  d'image ne disait rien à un lecteur d'écran.
  **SAINS, vérifiés (rien à faire)** : 0 erreur console sur les 5 pages, 0 ratio d'image faux, alt complets et
  non génériques, hiérarchie de titres sans saut, landmarks présents, ids uniques, tous les `aria-labelledby`
  et `aria-controls` résolus, aucun focusable piégé dans un `aria-hidden` (la copie du marquee partenaires est
  correcte : conteneur masqué, `tabindex="-1"` et alt vides), tous les `target="_blank"` avec `rel="noopener"`,
  jeu de la 404 déjà clavier et déjà annoncé (`role=button` + `aria-live`), fermeture de la lightbox qui rend
  le focus à la vignette d'origine (revérifié). Après correctifs : 0 débordement sur 5 pages × 9 largeurs.
  **OBSERVATION LAISSÉE EN L'ÉTAT** : les métas des cartes disciplines (« National / X30 Senior »…) n'apparaissent
  qu'au survol ; le `:focus-within` prévu ne se déclenche jamais puisqu'aucun élément focusable ne vit dans la
  carte. Le texte reste lu par les lecteurs d'écran et s'affiche en permanence sous 900 px, mais un visiteur
  desktop au clavier seul ne le verra pas. Corriger supposerait de revenir sur le parti pris de design validé
  le 18/07, donc rien n'est touché : à trancher avec Thomas.
  ⚠️ Rig : pane `visibilityState: hidden` toute la session (seules les iframes à largeur explicite mesurent
  juste) ; les captures headless doivent NEUTRALISER les reveals (une capture prise en plein balayage du kicker
  fait croire à un texte tronqué, faux positif attrapé aujourd'hui) ; `launch.json` pointait encore vers le
  scratchpad de la session du 31/07 (restauré vers le T7 en fin de run).

- 2026-07-31 (routine, AXE A : AMÉLIORER, volet COMPLÉTUDE) : chantier « le site lisible par les machines »,
  suite directe de la veille du 26/07. Aucun pixel ne bouge : tout se joue dans le head, à la racine et dans
  le sitemap. (1) **/llms.txt** créé à la racine selon la spec llmstxt.org (H1, résumé en citation, contexte
  factuel, puis liens décrits des 4 pages publiques, contacts et notes) : quand un partenaire potentiel demande
  à ChatGPT, Perplexity ou aux AI Overviews qui est TPRacing, ils tombent sur un résumé écrit par nous plutôt
  que sur une lecture approximative du HTML. Contenu strictement tiré des pages existantes et des mentions
  légales (RNA, date de déclaration, bureau, disciplines, contacts), rien d'inventé, rappel explicite que le
  seul numéro du pilote est le 47 pour couper court aux numéros d'archives. 3,1 Ko, servi en text/plain.
  Signalé en commentaire dans robots.txt. (2) **Graphe de données structurées relié** : jusqu'ici chaque page
  déclarait son entité dans son coin, sans lien entre elles. L'association reçoit un @id
  (`/#association`), une entité **WebSite** (`/#site`, inLanguage fr-FR, publisher = l'association) est
  ajoutée à l'accueil, et les pages secondaires s'y raccrochent : Person du pilote relié à l'association par
  @id (+ url, nationalité), ContactPage en isPartOf du site, et **la page légale reçoit enfin son JSON-LD**
  (WebPage + about/publisher + dateModified) alors qu'elle était la seule sans données structurées.
  **Fils d'ariane** (BreadcrumbList) ajoutés sur les 3 pages secondaires : c'est ce que Google affiche à la
  place de l'URL brute dans les résultats. (3) **Sitemap corrigé** : les lastmod dataient tous du 21/07 alors
  que les 5 pages avaient changé le 27 (défaut réel, un lastmod qui ment fait ignorer le signal par Google) ;
  passés au 31/07, date des modifications du jour. VÉRIFS : les 8 blocs JSON-LD des 5 pages parsés un par un
  (0 erreur, types attendus), sitemap revalidé en XML, llms.txt et robots.txt servis en 200, audit iframes
  5 pages × 1280/375 = 0 débordement, 0 ratio d'image faux, 0 erreur JS, titres intacts ; console vide ;
  captures headless desktop (accueil) et mobile (pilote) conformes. ⚠️ Rig : le pane est resté
  visibilityState hidden / innerWidth 0 toute la session (mesures top-level fausses, seules les iframes à
  largeur explicite sont fiables), les reveals ne se déclenchent pas dans une iframe hors écran (opacité 0
  attendue, pas un bug), et Chrome headless clampe --window-size=390 à ~500 px, ce qui coupe le texte dans
  les captures mobiles : l'audit iframes fait foi.
  RAPPEL GROUPÉ DES QUESTIONS OUVERTES (le précédent datait du 20/07, donc 1 par semaine maximum respecté) :
  (a) contraste de l'or #D49726 sur fond clair, 2,38:1 pour les petits labels Bebas, reco = or foncé #8F661A
  réservé à ces textes-là, rien appliqué sans accord ; (b) contenus qui débloqueraient 7 idées déjà conçues :
  calendrier et résultats de la saison, paliers de partenariat chiffrés, citations de partenaires, un scan de
  la signature de Thomas, choix des casques/karts pour un hall of fame, anecdotes pour un pilote.html en deux
  actes ; (c) validation de principe pour la frise « ils ont commencé en kart » (faits publics, aucune photo).

- 2026-07-27 (après-midi, routine, AXE B : CORRIGER, dimension auditée = PERF / POIDS RÉELS) :
  première passe perf approfondie depuis l'élargissement. MESURES : analyse statique des ressources
  eager des 5 pages (script) + réseau réel (Performance API). CONSTAT MAJEUR : l'accueil pesait
  ~9,4 Mo au chargement dont 8,88 Mo pour la vidéo galerie, téléchargée SANS aucun scroll — l'attribut
  autoplay du markup lance le fetch dès le parse, avant que l'IntersectionObserver (qui gérait déjà
  lecture/pause) ait pu servir ; preuve réseau : 2 requêtes mp4 au load. CORRIGÉ : autoplay retiré du
  markup + preload="none" (le poster de marque s'affiche, zéro octet vidéo), observateur de chauffe
  à 600 px (preload passe à auto → buffer à l'approche), play()/pause() à 25 % de visibilité comme
  avant, reduced-motion = contrôles affichés. PREUVE après correctif : 0 requête mp4 au load, puis
  sonde currentTime = lecture fluide dès que l'onglet est visible (readyState 4, +0,5 s par 500 ms).
  AUSSI CORRIGÉ : 13 images sous la ligne de flottaison passées en loading="lazy" (~440 Ko différés :
  héritage ×3, disciplines ×2, partenaires-stickers, logo asso, karting-pluie/simu/feed sur pilote,
  logo blanc des 5 footers) — l'accueil ne garde en eager que intro + emblème hero + 2 logos nav ;
  et le LCP de pilote.html (hero simulateur) reçoit fetchpriority="high" (l'accueil l'avait déjà pour
  l'emblème). SAINS (vérifiés, rien à faire) : Korataki 400 déclarée mais jamais téléchargée (fonts
  à la demande = coût nul), 3 fonts préchargées toutes utilisées, paire de logos nav volontairement
  eager (swap transparent/solide instantané, 54 Ko), pages secondaires ~215 Ko, insta-slides toujours
  chargées au premier survol seulement, CSS 32 Ko gzippé par Pages. Audit final : 5 pages × 1280/375
  en iframes = 0 débordement, 0 ratio d'image faux, comptes lazy conformes ; console vide partout.
  ⚠️ LEÇON DE RIG : cette session, le pane ET l'onglet Chrome piloté restent visibilityState:hidden
  en continu (captures CDP sans affichage réel) → Chrome DIFFÈRE le chargement média d'un onglet
  jamais visible (networkState LOADING mais 0 octet), alors que les IO tirent bien pendant les
  frames de capture. Preuve de lecture obtenue en frontant le vrai Chrome 6 s par osascript
  (activate + active tab index) avec sonde setInterval posée avant, puis focus restitué à Claude.

- 2026-07-27 (routine, AXE A : AMÉLIORER) : deux volets.
  (1) RÉCUPÉRATION : le backlog de la veille du 21/07 (8 idées sourcées, workflow 6 angles) dormait
  NON COMMITÉ sur le T7 depuis le run du 21 — retrouvé dans le diff local au moment du git pull,
  réintégré au backlog avec annotations (jeu.html annulé depuis, text-wrap + Speculation Rules
  refaits indépendamment le 26/07 et cochés). Leçon confirmée : toujours commiter le Journal AVEC
  le changement, et regarder un diff local avant de l'écarter.
  (2) IMPLÉMENTÉ (item de veille commun aux 21 et 26/07) : LE DÉCOR SUIT LE SCROLL EN CSS NATIF.
  Les mots géants outline (Presse, 47 galerie, 47 parcours pilote) dérivent lentement (translate
  3 % → -3 % de leur largeur) pendant la traversée du viewport via animation-timeline: view() +
  animation-range entry/exit — la propriété translate est utilisée à part pour ne pas toucher au
  positionnement absolu. La ligne de course passe en animation-timeline: scroll(root) pur CSS
  (compositor) ; le listener JS des 5 pages ne sert plus que de repli (early return si
  CSS.supports). Gardes : @supports + prefers-reduced-motion (mots statiques ; la ligne reste
  masquée en reduced-motion comme avant).
  BUG DE FOND DÉBUSQUÉ PAR LA VÉRIF : body avait overflow-x: hidden, ce qui fait de body un
  SCROLL CONTAINER — les timelines view() se référaient à body (qui ne défile jamais) et
  restaient figées sur des valeurs géométriques constantes. Correctif : body passe en
  overflow-x: clip (clippe sans créer de scroll container, Baseline), avec le hidden conservé
  au-dessus en repli pour les très vieux navigateurs ; html garde son overflow-x: hidden.
  VÉRIFS (parcours du combattant instructif) : pane navigateur masqué toute la session (rAF gelé,
  timeout) → headless : les timelines s'y résolvent mais NE SUIVENT PAS un scroll programmatique
  sous virtual-time (elles ont bougé pendant le vol d'un smooth scroll d'ancre, preuve du câblage,
  sans se stabiliser) → PREUVE FINALE dans le Chrome connecté : onglet d'abord en arrière-plan
  (timelines INACTIVES, currentTime null — un onglet caché fige tout), une capture fronte
  l'onglet et tout s'anime : scaleX de la ligne = 0,550 à 55 % de scroll et 0,850 à 85 %
  (correspondance exacte), dérive mesurée 3 % (avant entrée) → 1,98 % (en traversée) → -3 %
  (après sortie). Audit final headless 5 pages × 1280/375 : 0 débordement (important après le
  passage à clip), 0 titre pathologique, 0 ratio faux, bloc speculationrules toujours présent ;
  console vide (accueil + pilote, vrai Chrome). Onglet de test fermé, cadres de test supprimés.
  Au passage : l'item @starting-style du backlog est réglé par la vérif (la fermeture de la
  lightbox fond déjà, hypothèse de veille fausse) ; corner-shape évalué puis REPORTÉ en
  connaissance de cause (bénéfice réel modeste vs risque de régression sur tous les composants
  biseautés dans le navigateur dominant).

- 2026-07-26 (routine, AXE C : S'ADAPTER, veille tendances) : premier jour de veille depuis
  l'élargissement de la mission. Workflow de 5 éclaireurs en parallèle (écuries hors F1 déjà vues /
  sites persos de pilotes / sites primés Awwwards-CSSDA / tendances webdesign 2026 / nouveautés de la
  plateforme web), consigne stricte : aucune URL citée sans avoir été fetchée. ~35 patterns récoltés,
  distillés en 16 entrées sourcées au backlog (11 actionnables, 5 en attente de Thomas) + 4 écartés
  assumés. Sites les plus riches : audif1.com (next-race aux accordéons qui replient la trace),
  cadillacf1team.com (ScrambleText de chronométrage, analyse par circuit), charlesleclerc.com et
  collabcapitolium.fr (SOTD Awwwards, HTML inspecté), dorianepin.com / emilien-denner.com /
  theopourchaire.com (structuration des sites de pilotes), scroll-driven-animations.style et les docs
  Chrome/MDN/WebKit pour la plateforme. Pièges de veille consignés : verstappen.com=403,
  racingbulls.com=ECONNREFUSED, hyundai-motorsport.com=TLS mort, ferrari.com=rendu 100 % client,
  teamwrt.com n'existe pas (vrai domaine : w-racingteam.com) ; méfiance envers les blogs SEO « guide
  2026 » (un support navigateur faux corrigé par caniuse).
  IMPLÉMENTÉ LE JOUR MÊME (l'idée convergente de 3 terrains sur 5) : NAVIGATION INSTANTANÉE par
  Speculation Rules — bloc script type=speculationrules dans le head des 5 pages (prerender des liens
  internes, eagerness moderate) : au survol d'un lien de nav, la page cible est pré-rendue en
  arrière-plan et le morph du logo en View Transition se joue sans latence réseau ; les navigateurs
  sans support ignorent le bloc (rien à dégrader). Garde-fou ajouté dans le script d'intro de
  l'accueil : une page pré-rendue (document.prerendering) saute l'intro et pose le drapeau de session
  (un pré-rendu = le visiteur navigue déjà dans le site). BONUS TYPO du même lot : text-wrap: balance
  sur h1/h2/h3 et text-wrap: pretty sur les paragraphes (fini le mot orphelin en dernière ligne ;
  valeurs ignorées par les navigateurs anciens, risque zéro).
  Vérifs : audit 5 pages × 1280 et 375 en iframes fraîches (bloc présent + JSON valide partout,
  0 débordement, 0 titre pathologique, 0 ratio d'image faux), hero toujours sur 2 lignes, intro jouée
  puis retirée normalement, console vide, HTMLScriptElement.supports('speculationrules')=true dans le
  pane. NB honnête : le pré-rendu effectif n'est PAS observable dans le pane piloté (DevTools attaché
  inhibe le preloading, activationStart=0 même après survol réel) — la syntaxe est conforme aux
  exemples MDN/Chrome et le mécanisme est un pur hint sans risque. Prod smokée après push : 5 pages en
  200, bloc et règles text-wrap en ligne. T7 non monté → travail sur clone frais depuis GitHub.

- 2026-07-25 (soir, demandes Thomas : retrait de la page Réflexes + feed Insta à jour) :
  (1) PAGE RÉFLEXES RETIRÉE (« ça en fait trop, laisse juste sur la page 404 ») : jeu.html et
  og-jeu.jpg supprimés, liens « Réflexes » retirés de la nav et des pieds de page des 5 pages,
  carte d'appel « Pit stop » et son CSS retirés de l'accueil, entrée sitemap supprimée, sélecteurs
  orphelins purgés de styles.css, bloc « Défier un ami » (qui pointait vers l'URL supprimée) retiré
  de reflexes.js. Le jeu VIT toujours sur la 404 (portique + reflexes.js + styles .depart partagés
  dans styles.css) : testé en local, allumage + JUMP START OK, console vide.
  (2) FEED INSTA MIS À JOUR à la demande : nouveau post du 21/07/2026 repéré sur
  @thomaspaponeracing (shortcode DbDIlw9DNT-), « Retour sur mon premier roulage en Caterham ! »
  au circuit d'Alès : carrousel de 5 slides (4 photos + 1 vidéo onboard, slide 4). Les 5 visuels
  récupérés en pleine résolution via le Chrome connecté (recette presse-papiers), self-hébergés en
  WebP 720 (assets/insta/post-2026-07-21*.webp, ~350 Ko dont l'essentiel chargé au survol
  seulement) ; le poster de la slide vidéo sert d'image fixe dans le défilement au survol.
  Tuile insérée en tête de grille (3 posts + « Tout voir »), reveals ré-échelonnés 0/1/2/3.
  BONUS : la tuile « Tout voir » qui ouvrait seule la 2e rangée en 4:5 à côté de deux cases vides
  passe en bandeau pleine largeur dans ce cas (règle :nth-child(3n+1), même traitement que le
  mobile) : la grille reste équilibrée quel que soit le nombre de posts. Vérifs : 5 pages × 375 et
  1280 (0 débordement, 0 ratio faux, 0 lien Réflexes résiduel), captures grille desktop + mobile,
  console vide, prod smokée après push.

- 2026-07-25 (routine, AXE B : CORRIGER, dimension auditée = LIENS INTERNES ET EXTERNES) : première
  passe complète sur les liens depuis leur mise en place. Périmètre : 6 pages, 111 assets référencés,
  36 liens externes, ancres, pieds de page, nommage accessible.
  CE QUI EST SAIN : aucun lien interne cassé, aucune ancre morte (y compris les ancres cross-page
  index.html#association / #partenaires depuis les 5 autres pages) ; les 111 assets référencés
  (images AVIF/WebP + variantes 760 px, polices, JS, vidéo, favicons, manifeste) répondent 200 EN PROD
  (contrôle utile : GitHub Pages est sensible à la casse, pas le Mac) ; les 12 sites de partenaires
  répondent 200 ET appartiennent toujours à la bonne entreprise (titres de page relus un par un, pas
  seulement le code HTTP : un domaine expiré ou parké répond 200 lui aussi) ; les 2 articles du
  Progrès sont en ligne avec les bons titres ; les 2 posts Instagram liés existent toujours ; tous les
  liens externes ont target=_blank + rel=noopener ; canonical et og:url cohérents sur les 5 pages
  indexables, 404 en noindex, sitemap à jour (jeu.html inclus), mailto correctement encodé.
  NB : LinkedIn (999) et Facebook (400) renvoient des codes anti-robot en ligne de commande, ce n'est
  pas une rupture de lien ; les 2 reels MyCitee sont en ligne (compte et dates confirmés) mais leur
  légende n'est plus relisible hors session connectée (mur de connexion) — l'intitulé Partie 1 / 2
  avait été vérifié le 16/07.
  CE QUI A ÉTÉ CORRIGÉ LE JOUR MÊME : (1) le pied de page de la 404 ne proposait AUCUN lien vers
  l'accueil : la rangée avait été copiée de l'accueil, qui omet légitimement « L'association »
  puisqu'on y est déjà — lien ajouté, la règle « le pied omet la page courante » vaut maintenant sur
  les 6 pages ; (2) la page mentions légales se liait À ELLE-MÊME dans sa ligne de bas de page (seule
  page du site dans ce cas) : passée en texte simple ; (3) l'intitulé « L'association » menait à deux
  cibles différentes selon qu'on cliquait dans la nav (index.html#association) ou dans le pied
  (index.html) : même libellé, même destination désormais, sur les 4 pages concernées ; (4) sur
  contact.html deux liens « Devenir partenaire » coexistaient avec des destinations différentes (la
  section partenaires depuis la nav, un email pré-rempli depuis le bandeau) : aria-label
  « Devenir partenaire, nous écrire par email » sur le bouton, sans toucher au libellé affiché ;
  (5) assets/logo-couleur.png (15 Ko) publié sans être référencé nulle part (c'était le fichier source
  de l'icône PWA) : retiré du dépôt, récupérable dans l'historique git.
  Vérifs : re-audit complet (0 défaut restant), 6 pages × 375 et 1280 en iframes fraîches (0
  débordement, 0 ratio d'image faux, pied de page non débordant), console vide, captures des deux
  pieds de page modifiés. ⚠️ Le pane navigateur était masqué (viewport 0×0, mesures fausses) →
  contrôle visuel fait en Chrome headless via une page-cadre qui fait défiler la page en iframe
  jusqu'au pied. NB : le T7 n'était pas monté, travail sur un clone frais depuis GitHub.

- 2026-07-21 (routine, AXE A : rubrique « Réflexes », entrée de Journal rétablie le 25/07 — le commit
  277951c n'avait pas journalisé) : le test de réaction façon départ F1 vivait caché sur la page 404,
  où presque personne ne le voit. Promu en VRAIE page `jeu.html` (nav des 6 pages, sitemap 0.5,
  canonical + carte OG dédiée og-jeu.jpg, JSON-LD), logique sortie dans assets/js/reflexes.js et
  partagée avec la 404 qui garde une version courte, et carte d'appel ajoutée sur l'accueil.

- 2026-07-21 (décision Thomas) : ROUTINE ROUVERTE EN PERMANENTE ET MISSION ÉLARGIE. La clôture du
  20/07 est annulée : Thomas veut un site « continuellement mis à jour, corrections de défauts,
  adapté aux tendances, avec des audits sur internet sur ce qui pourrait être ajouté/modifié ».
  Le prompt de la tâche planifiée amelioration-site-tpracing a été réécrit en programme
  d'amélioration continue à 3 AXES en rotation (pas le même axe plus de 2 jours de suite,
  au moins 1 jour d'audit et 1 jour de veille par semaine, axe du jour noté au Journal) :
  A. AMÉLIORER : backlog design + complétude, comme avant.
  B. CORRIGER : audit approfondi d'une dimension en rotation (perf, a11y, SEO + résultats Google
  réels, liens internes/externes, rendu 320→1680, console, qualité visuelle par captures zoomées)
  puis correction le jour même.
  C. S'ADAPTER : veille tendances sur internet avec de vrais liens (écuries F1/F2/F3/GT, pilotes
  pros, karting, studios primés Awwwards/FWA/CSSDA, tendances webdesign, nouveautés CSS/JS
  utilisables en statique) → idées concrètes sourcées au backlog, une implémentée si actionnable ;
  les tendances s'adaptent à la charte, jamais l'inverse.
  Garde-fous inchangés : interdiction de s'auto-supprimer/désactiver, items bloqués sur Thomas
  préparés hors ligne seulement, jamais de changement gratuit (« RAS » au Journal sinon), rappel
  des questions ouvertes au plus 1×/semaine. Les questions en attente listées dans la clôture
  du 20/07 restent valables telles quelles.

- 2026-07-20 (routine, dernier jour : cartes OG secondaires + audit final de clôture) : deux volets.
  (1) CARTE OG CONTACT : contact.html partageait la carte de l'accueil (« Le volant se transmet »,
  hors sujet) et mentions-legales.html n'avait AUCUNE image de partage. Créé og-contact.jpg
  (1200×630, 100 Ko) avec la recette exacte des cartes du 12/07 : photo partenaires-stickers
  (kart 324, stickers sponsors lisibles = le bon visuel pour un message « partenariat »), rognage
  auto du cadre incrusté, étalonnage duotone marine dominant / or désaturé (gamma 1,5 pour tirer
  les murs clairs vers les médiums marine), scrim bas, logo BLANC, kicker Bebas pastille damier
  « Partenariat / Presse / Questions », titre Korataki « Parlons de / votre projet », filet or +
  url, liseré or. Câblé og:image + twitter:image + alt sur contact.html ; mentions-legales.html
  complétée (og:description, og:image carte accueil générique, bloc twitter entier).
  (2) AUDIT FINAL 5 PAGES (workflow 5 dimensions : SEO/meta, intégrité des références, liens
  externes, charte, a11y — chaque constat contre-vérifié par un agent chargé de le RÉFUTER) :
  6 défauts confirmés, 4 réfutés (dont 2 déjà en cours de correction et SMD→Hexagone = choix
  documenté). Corrigés : twitter:description manquant sur contact (ajouté aussi sur mentions) ;
  lastmod du sitemap périmés (passés au 20/07) ; embleme-3d.png ORPHELIN de 210 Ko publié pour
  rien (retiré du dépôt, récupérable dans l'historique git — seul le .webp est utilisé) ;
  16 logos nav/footer sans width/height (attributs anti-layout-shift ajoutés sur les 5 pages) ;
  pile print « Bebas Neue » hors charte (→ 'Arial Narrow' comme les autres piles) ; aria-label
  posé sur des <div> génériques .foot-reso (nommage interdit par ARIA sur generic → role="group",
  5 pages). ⚠️ PIÈGE DÉCOUVERT en vérifiant : ajouter width/height à un logo dont le CSS ne fixe
  que la hauteur rend l'attribut width EFFECTIF (logo footer étiré 585×52) et, combiné à
  max-width:100 % dans un parent dimensionné par le contenu, la largeur peut s'effondrer à 0 →
  correctifs `nav .logo img, footer img { max-width:none }` + `footer img { width:auto }`, et
  l'audit des ratios exclut désormais les images en object-fit:cover (recadrage éditorial voulu).
  Vérifs : 5 pages × 1280 + 375 en iframes fraîches (cache CSS busté par fetch reload — un
  ?fresh sur la PAGE ne rafraîchit PAS la feuille de style), 0 ratio faux, 0 débordement,
  console vide, footer 61×52 et nav 97×42 mesurés au pixel. Prod smokée après push.

  🏁 CLÔTURE DE LA ROUTINE (20/07/2026 = terme fixé) : la tâche planifiée quotidienne
  amelioration-site-tpracing s'arrête aujourd'hui. En 11 jours : site passé de 2 à 5 pages
  (+ 404 de marque), DA charte sur-mesure (emblème 3D, intro circuit, stings AE), bande
  partenaires, presse, feed Insta automatisé (la routine maj-feed-insta-site CONTINUE, elle),
  mentions légales, PWA, impression, accessibilité, perfs (AVIF+srcset, 0 requête tierce),
  SEO (indexé, cartes OG partout). TOUT ce qui reste au backlog attend une décision ou un
  contenu de Thomas : palmarès (chiffres), actus/prochaine course (dates), paliers de
  partenariat (montants), citations partenaires, scan de signature, photos casques/machines,
  anecdotes pilote, contraste de l'or sur fond clair (question du 15/07 toujours ouverte).
  Pour relancer une amélioration : répondre à ces questions puis recréer une tâche planifiée
  (ou demander la modif directement, le dépôt du T7 + ce fichier restent la référence).

- 2026-07-19 (routine, complétude : impression / PDF de marque) : nouvel item ajouté au backlog
  puis réalisé. Le site n'avait aucune feuille d'impression : un partenaire ou un journaliste qui
  imprimait le contact ou la page pilote (ou faisait « Enregistrer en PDF ») obtenait les fonds
  marine sombres gourmands en encre, du texte blanc invisible sur papier et tout le décor animé.
  Ajout d'un bloc `@media print` dans styles.css (aucun asset, ~130 lignes CSS) : (1) fond blanc,
  encre sobre, coupe des dégradés/trames/ombres/halos ; (2) en-tête = papier à en-tête, nav
  statique avec le LOGO COULEUR sur filet or, liens de nav masqués ; (3) sections sombres
  (.hero, .hero-pilote, .hero-404, .section-marine, .contact-tete, .legal-tete, .contact-cta)
  repassées en encre sur blanc, titres marine, accent or conservé en couleur ; (4) décor retiré
  (#intro, marquee, mots géants, bande origines, emblèmes filigranes, ligne de course, lightbox,
  numéro 47 déco, vidéo) ; (5) tous les `.rvl` forcés visibles (sinon le contenu sous la ligne de
  flottaison, jamais révélé au scroll, manquerait à l'impression) ; (6) boutons neutralisés
  (contour lisible au lieu d'aplats), liens de contenu suivis de leur URL, cartes/photos non
  coupées entre deux pages ; (7) pied de page sobre + rappel « tpracing.github.io / email » en
  Bebas. La section « Derniers posts » Instagram est laissée telle quelle (domaine de la routine
  maj-feed-insta-site). Vérifié en simulant le média print à l'écran (bascule de la condition
  @media) sur les 5 pages : en-tête logo couleur + filet or, titres marine, corps foncé, footer
  blanc + URL, 18 logos partenaires en bande figée, 0 débordement horizontal ; rendu de contact
  capturé (letterhead propre). Confirmé que l'écran n'est pas affecté (hero sombre, nav fixe,
  console propre). BONUS corrigé au passage : le Facebook du pilote (affiché sur la page) manquait
  dans le `sameAs` du JSON-LD Person → ajouté (6 profils, JSON revalidé).

- 2026-07-19 (demandes Thomas : page contact + réseaux au footer partout) : (1) NOUVELLE PAGE
  `contact.html` dans la DA du site : en-tête marine (kicker damier « Contact », h1 « Parlons de votre
  projet » à l'échelle des pages secondaires, groupes insécables), 3 cartes blanches liseré or (Par
  email / Sur LinkedIn avec note « réponse la plus rapide » / Sur les réseaux @thomaspaponeracing),
  bandeau CTA marine « Envie d'écrire la suite avec nous ? » (mailto pré-rempli objet « Partenariat
  TPRacing » + lien vers le mur partenaires), ligne info asso + lien mentions légales. PAS de
  formulaire : cohérent avec la politique zéro collecte. JSON-LD ContactPage, canonical, og:,
  sitemap (0.6). La section contact de l'accueil devient un PONT (bouton unique « Nous contacter »).
  (2) FOOTER UNIFIÉ : les 6 icônes réseaux carrées biseautées (Insta, TikTok, YouTube, Twitch,
  LinkedIn, Facebook) sont désormais au footer des 5 PAGES (décision Thomas 19/07, assouplit la
  séparation stricte des entités) — nuance conservée : LinkedIn pointe vers la PAGE ASSOCIATION sur
  les pages asso (accueil, contact, mentions, 404) et vers le PROFIL du pilote sur pilote.html ;
  CSS .foot-reso migré du <style> de pilote vers styles.css. (3) NAV : lien « Contact » sur les
  5 pages (visible aussi en mobile), actif sur la page. Vérifs : audit 5 pages × 8 largeurs (titres,
  débordements, 6 icônes présentes) = OK partout ; h1 contact = 1 ligne à 1280, 2 lignes propres en
  mobile ; captures desktop + mobile. Prod vérifiée, fichier Google intact.

- 2026-07-09 : v1 → v3 : création du site, deux pages, publication GitHub Pages, Search Console.
- 2026-07-10 : v4 : DA charte (emblème 3D or, emblème contour en motif, bande origines, signature) ;
  vidéo SERA montée (fondus, étalonnage assorti, carton logo minimal) et intégrée à la galerie.
- 2026-07-10 : Favicon de marque. Silhouette plate du monogramme TP rendue depuis le path
  vectoriel de l'emblème (rasteriseur even-odd maison en PIL, contreformes correctes),
  dégradé or F0CE7A→C0861E sur tuile marine arrondie. Jeu complet : favicon.svg (crisp, 1,3 Ko),
  favicon.ico 16/32/48, favicon-32/16.png, apple-touch-icon 180 plein cadre (iOS remasque),
  icon-192. Ajout meta theme-color #1E2635 sur les 2 pages. Vérifié local (SVG rendu OK,
  5 fichiers en 200, pas d'overflow, console propre) puis prod. Poids total ~22 Ko.
- 2026-07-10 : Correction (retour Thomas « je préférais le logo principal en icône, trop doré »).
  Favicon régénéré depuis le LOGO PRINCIPAL (logo-couleur-degrade.png, marine dominant + accent or) :
  ico + 32/16 sur fond transparent (logo seul), apple-touch/icon-192 sur tuile blanc cassé #F6F7FC
  (le logo couleur est fait pour fond clair). Tuile or sur marine + favicon.svg supprimés.
  theme-color marine conservé. Règle retenue : icône du site = logo principal, jamais un monogramme
  or inventé (voir mémoire feedback).
- 2026-07-10 : Emblème 3D du hero repensé (retour Thomas « pas tout doré, le bleu brillant en 3D
  pour qu'il se démarque, dans la charte »). Re-render PIL depuis les masques séparés du logo
  (logo_navy_full + logo_gold_overlay du T7) : corps marine en BLEU MÉTALLISÉ brillant (dégradé
  acier 40639C→0B1220, sheen diagonale + streak spéculaire, biseau rim clair haut-gauche / sombre
  bas-droite), élan + damier en OR propre (remap luminance vers rampe métallique, fini le bout noir
  bavé de l'original), extrusion 3D bas-droite (flancs acier sombre). embleme-3d.webp 54 Ko
  (1511×1093), attrs width/height + alt MàJ, halo hero passé en bleu froid + fin rim or.
  Vérifié desktop + mobile 375 (pas d'overflow, console propre).
- 2026-07-10 : Emblème 3D, retouche (retour Thomas « gaffe au dégradé, ça fait une vaguelette »).
  La vaguelette venait du voile spéculaire DIAGONAL (bande de lumière -28° traversant le T et l'élan)
  + du remap de la texture or d'origine. Supprimés : dégradés désormais VERTICAUX propres (marine
  acier 4468A2→0B1220, or F0C963→B67C1E), relief conservé (extrusion bas-droite + biseau rim).
  Rendu brossé métal net, zéro ondulation. webp 50 Ko. Vérifié desktop + mobile 375.
- 2026-07-10 : Emblème 3D, version APLATS (retour Thomas « le bord jaune/bleu n'est pas droit, utilise
  l'emblème sans dégradé du logo principal »). La frontière ondulée venait des masques mous du T7 :
  re-source depuis `logo couleur.ai` rasterisé net en fitz (zoom 20), séparation or/bleu PAR COULEUR
  (bords vectoriels droits), RACING recadré par détection du gap. Faces en APLATS (marine 24314 9,
  or D49726, aucun dégradé de surface), relief par biseau de bord + extrusion 3D bas-droite. Bord
  or/bleu maintenant droit et franc. webp 37 Ko (1561×1106, attrs MàJ). Vérifié desktop + mobile 375.
- 2026-07-12 : Cartes Open Graph dédiées 1200×630 (une par page). Avant, le partage LinkedIn/WhatsApp/X
  affichait une photo brute (hero-2022.jpg / poster-pilote.jpg) mal recadrée et sans marque. Créé 2 cartes
  assorties en PIL (script scratchpad) : étalonnage split-tone marine dominant / or en accent comme les
  photos du site (colorize + voile marine + vignette), scrim bas marine profond, logo BLANC (règle charte
  fond sombre), kicker Bebas avec pastille damier or (pas de tiret), titre Korataki bold, filet or + url,
  rim or. Accueil = kart 324 + « Le volant se transmet » ; pilote = simu (visage de Thomas) + « Thomas
  Papone / Pilote / Karting / Simracing ». Supersampling ×2 pour la netteté du texte. Câblé og:image +
  og:image:width/height/alt/type + og:site_name + carte Twitter (summary_large_image) sur les 2 pages.
  Vérifié : pages + images en 200 (og-accueil 104 Ko, og-pilote 65 Ko), JPEG 1200×630 valides, HTML bien
  formé, fichier Google intouché. NB : launch.json « site-tpracing » repointé vers le dossier sur le T7
  (l'ancien chemin Desktop avait disparu après réorg du 11/07).
- 2026-07-13 : Page 404 de marque (complétude). Avant, une URL erronée sur tpracing.github.io tombait sur la
  404 générique GitHub. Créé `404.html` sur mesure, dans la DA du site : fond marine dégradé + trame, gros
  « 404 » en contour or (reprise des num-outline), emblème TP contour géant en filigrane derrière le chiffre,
  pastille damier « Erreur 404 », titre Korataki « Sortie de piste » (métaphore course, zéro tiret), lead, et
  deux boutons charte (Retour à l'accueil / Découvrir le pilote) + liseré damier bas. Réutilise styles.css, la
  nav et le footer. ⚠️ Chemins TOUS root-relatifs (/assets, /index.html…) car GitHub Pages sert la 404 depuis
  n'importe quel niveau de path ; page en noindex, hors sitemap. Vérifié local desktop 1280 + mobile 375 (aucun
  débordement, console propre), puis prod : /404.html en 200, et une URL inexistante renvoie bien la page
  « Sortie de piste » avec statut HTTP 404. Fichier Google intouché.
- 2026-07-13 : Galerie « En piste » — agrandissement au clic (lightbox). Avant, les 6 photos de course n'étaient
  cliquables nulle part ; on ne pouvait pas les voir en grand. Ajout d'une lightbox maison en vanilla JS (aucune
  dépendance, ~+80 lignes JS dans index.html + ~130 lignes CSS dans styles.css, poids négligeable, zéro image
  nouvelle). Récit design conforme à la charte : fond marine profond (#060916) + trame carbone + halo or, photo
  affichée en PLEIN CADRE (contain, jusqu'à 1120px / 74vh — révèle l'image entière alors que la grille la rogne en
  3/2), cadre à brackets or (réutilise .frame), légende Bebas avec pastille damier or (reprise du kicker, zéro
  tiret), compteur « 03 / 06 » en Korataki contour or, boutons carrés biseautés charte (fermer + flèches). Le fond
  or/marine du dégradé n'est pas séparé : réutilise les tokens de la charte. Accessibilité soignée : chaque photo
  devient role=button tabindex=0 avec aria-label « Agrandir : {légende} » + repère loupe ⤢ au survol/focus ;
  dialog aria-modal ; ouverture au clic/Entrée/Espace ; Échap ferme ; flèches ←/→ naviguent (bouclage) ; piège à
  focus (Tab reste dans la lightbox) ; focus mis sur « Fermer » à l'ouverture (via double rAF, sinon l'élément est
  encore visibility:hidden) et RENDU à la photo d'origine à la fermeture ; scroll de page verrouillé pendant
  l'ouverture ; préchargement des vignettes voisines pour une nav fluide ; transitions coupées en
  prefers-reduced-motion. Progressive enhancement : tout est injecté en JS, donc sans JS la galerie reste des
  images statiques (pas de repère trompeur). La vidéo SERA et la tuile Instagram @thomaspaponeracing sont exclues
  (non cliquables, intactes). Vérifié local desktop 1280 (ouverture, ←/→ + bouclage, Échap, clic-fond, focus rendu)
  ET mobile 375 (flèches repositionnées en bas, image dans le cadre, zéro débordement horizontal), console propre.
  Puis prod : accueil 200, .lightbox présent dans styles.css et lb-scene dans index.html. Fichier Google intouché,
  page pilote et sitemap non modifiés.
- 2026-07-15 : Accessibilité, parcours clavier (complétude + finition, les 3 pages). Avant, seule la
  lightbox d'hier avait un style de focus : en naviguant au clavier, les liens de nav, les boutons et le
  footer n'avaient aucun repère fiable, et aucune page n'avait de `<main>` ni de lien d'évitement.
  Ajouts : (1) lien d'évitement « Aller au contenu », premier arrêt de tabulation, en pastille or à
  coin biseauté qui glisse de DERRIÈRE la barre de nav (z-index inférieur) et se pose juste dessous
  (84 px desktop, 66 px mobile) sans jamais masquer les liens ; (2) anneau de focus deux tons qui
  reprend la règle charte du logo, marine sur fond clair / or sur fond sombre, avec le filet de la
  couleur opposée collé à l'élément (l'or seul ne se détache pas du blanc cassé) ; il bascule tout seul
  quand la nav passe en solide au scroll ; (3) les boutons sont détourés au `clip-path`, qui rogne
  outline ET ombre portée : anneau posé en `inset` à l'intérieur du bouton ; (4) `<main id="contenu">`
  sur les 3 pages + `aria-label` sur la nav. Bug corrigé au passage : le lien du logo perdait son nom
  accessible dès que la nav passait en solide (les 2 logos se relaient en `display:none`, et un `img`
  masqué sort de l'arbre d'accessibilité, donc plus aucun `alt` lisible) → `aria-label` porté par le
  lien, `alt=""` sur les deux images. Vérifié en local desktop 1280 + mobile 375 : 23 éléments
  focusables sur l'accueil, 17 sur pilote, 11 sur la 404, TOUS avec un repère visible (mesuré au
  navigateur, pas à l'œil) ; les deux états de nav testés ; lightbox d'hier intacte (ouverture,
  légende, compteur, Échap) ; zéro débordement horizontal, console propre. Prod OK : les 3 pages,
  styles.css, sitemap, robots et le fichier Google en 200, une URL inexistante rend toujours la 404
  de marque. Zéro image ajoutée (CSS + attributs seulement).
  ⚠️ NB technique : le T7 n'était pas branché, le dépôt (qui y vit depuis le 12/07) était donc
  introuvable → travail fait sur un clone frais depuis GitHub, poussé normalement. Sur le T7, faire
  un `git pull` avant toute nouvelle modif locale, sinon divergence.

  ❓ QUESTION POUR THOMAS (décision de DA, rien n'a été touché) : l'or de la charte #D49726 sur le
  fond blanc cassé ne donne que **2,38:1**, alors que le minimum légal/AA pour du petit texte est de
  4,5:1. Ça concerne les kickers (« ASSOCIATION DE SPORT AUTOMOBILE », « LE PILOTE »…) en Bebas ~18 px
  sur les sections claires : lisibles pour toi, pénibles en plein soleil ou pour une vue fatiguée.
  Trois options, je n'en applique aucune sans ton accord :
  1. Ne rien changer : fidélité totale à la charte, on assume le défaut de contraste.
  2. Un or foncé UNIQUEMENT pour ces petits textes sur fond clair (ex. #8F661A, même teinte, 4,81:1) ;
     l'or #D49726 reste partout ailleurs (aplats, filets, boutons, fonds sombres). C'est ma reco.
  3. Passer les kickers sur fond clair en marine, l'or ne servant plus que de pastille damier.
  À noter : sur fond sombre l'or est déjà bon (5,96:1), il n'y a donc rien à corriger là.
- 2026-07-16 : Accueil — mur de partenaires « Ils nous font confiance » (demande de Thomas). 18 logos
  fournis dans ~/Desktop/Logo Partenaires, optimisés en WebP (trim des marges + flatten sur blanc +
  resize 560px, total ~250 Ko) et posés sur des tuiles blanches à coin biseauté (grille 6/3/2 selon
  l'écran, survol = lift + liseré or). Section insérée dans #partenaires entre les cartes de valeur et
  le CTA, titre Korataki + kicker damier « Ils nous soutiennent » + « Et vous, pourquoi pas ? » qui
  amène au CTA. 13 logos cliquables vers le site du partenaire (URL vérifiées en 200 ; DMPI, AMS, GPI,
  Midas, Les Frang'Ain laissés non cliquables faute de site fiable). Note : tous les logos affichés
  (actifs comme anciens soutiens) car Thomas a fourni les 18 ; GPI = Grayel Protection Incendie, SMD =
  groupe Hexagone Motors. Vérifié desktop 1280 (6 col) + mobile 390 (2 col), zéro débordement, console
  propre. En ligne.
- 2026-07-16 : Pilote — section « Derniers posts » Instagram (demande de Thomas, « feed maison » choisi
  parmi 3 options). Récupéré ses 2 publications actuelles via le Chrome connecté (@thomaspaponeracing) ;
  vignettes téléchargées (endpoint /p/{code}/media/?size=l) et self-hébergées en WebP 4:5 (assets/insta/,
  ~110 Ko). Grille 3 tuiles (2 posts + tuile marine « Tout voir @thomaspaponeracing ↗ »), pastille
  Instagram maison en SVG, date en surimpression, survol = zoom + liseré or. Le JS rend n'importe quelle
  tuile marquée « réel » en VIDÉO qui joue en muet au défilement (même mécanisme que la vidéo SERA,
  coupé en prefers-reduced-motion) : prêt pour ses futurs réels, aucun aujourd'hui (il n'a que 2 posts
  photo). Placé UNIQUEMENT sur pilote.html (règle de séparation des entités). Vérifié desktop 1280 (3 col)
  + mobile 390 (2 col + bandeau pleine largeur), zéro débordement, console propre. En ligne.
  ❓ EN ATTENTE DE THOMAS : le feed Insta est une photo à l'instant T : pour qu'il se rafraîchisse seul
  il faut brancher la routine sur le Chrome connecté (noté au backlog).
- 2026-07-16 : Accueil — section « Ils parlent de nous » (suite de la demande de Thomas). Les articles du
  Progrès introuvables depuis mes recherches US ont été trouvés via une recherche Google DANS SON Chrome
  (résultats géolocalisés France) : « Thomas, jeune espoir du sport automobile » (23/04/2024, /societe/) et
  « Karting : un bel avenir se dessine pour le jeune Thomas Papone » (28/08/2024, /sport/), les 2 vérifiées
  en 200 avec og:title conforme. L'interview MyCitee (2 reels @myciteemedia, trouvés via son
  taplink.cc/thomaspaponeracing) : titres et liens vérifiés dans son Chrome connecté (caption « THOMAS
  PAPONE, PILOTE DE KARTING — Nouvelle interview - Partie 1/2 »). Section posée entre #partenaires et la
  galerie : mot géant « Presse » en fond, kicker damier « Dans les médias », 3 cartes blanches à liseré or
  haut (écho des cartes partenaires) : média en Bebas or + date après slash (pas de tiret), titre de
  l'article entre guillemets en Inter, « Lire l'article ↗ » ; la carte MyCitee porte 2 chips biseautées
  « Partie 1 / Partie 2 » (reprise des chips réseaux de la page pilote). Cartes cliquables entières pour
  Le Progrès. Pas de vignettes presse : les photos des articles sont © Le Progrès et les covers de reels
  exigent un login — texte seul, zéro risque de droits. Liens vers médias EXTERNES donc conformes à la
  séparation des entités (pas les réseaux du pilote). Vérifié desktop (3 cartes en ligne) + mobile 390
  (1 colonne), zéro débordement, console propre, ordre des sections OK (partenaires → presse → galerie).
  En ligne.
- 2026-07-16 : Micro-interaction de nav (finition design, les 3 pages via styles.css seul). Avant, les
  liens de nav n'avaient qu'un changement de couleur au survol et l'actif un simple `border-bottom`
  statique. Ajout d'un soulignement or de 2 px en `::after` qui GLISSE : `scaleX(0)` au repos, entre par
  la gauche au survol/focus (`transform-origin` gauche) et ressort par la droite (origin droite) quand on
  quitte ; il reste plein sur le lien actif (« Le pilote » sur pilote.html). Le bouton plein « Devenir
  partenaire » est exclu (`:not(.nav-cta)`), et la règle marche dans les deux états de nav (or sur le
  hero sombre, or sur la barre claire au scroll). `padding-bottom` de 5 px pour aérer le trait sous le
  texte ; transition coupée en `prefers-reduced-motion`. Vérifié en local desktop 1280 (repos = aucun
  trait, état survol forcé = trait exactement à la largeur de chaque libellé et absent sous le CTA, nav
  solide claire OK) ET mobile 375 (actif souligné, zéro débordement horizontal), console propre. Prod
  après ~25 s : CSS à jour, les 3 pages + sitemap + robots + fichier Google en 200. Zéro image ajoutée
  (CSS seul, poids négligeable).
- 2026-07-17 : Feed Insta automatisé (accord de Thomas). Nouvelle tâche planifiée dédiée
  « maj-feed-insta-site » (quotidienne, 10 h, tourne quand l'app Claude est ouverte) : lit la grille
  @thomaspaponeracing dans le Chrome connecté, compare les shortcodes à ceux de pilote.html, télécharge
  les vignettes des nouveaux posts (endpoint /media/ pour les photos, rognage de screenshot pour les
  réels), met à jour la grille (max 5 posts + « Tout voir »), vérifie en local, pousse, et ne journalise
  que s'il y a du changement. Les réels restent en vignette + pastille lecture tant que Thomas ne fournit
  pas le fichier vidéo source (autoplay possible ensuite via data-video). La routine design
  amelioration-site-tpracing a aussi été corrigée (chemin T7 au lieu du Desktop disparu) et ne touche
  plus à cette section. NB : premier « Run now » conseillé pour pré-approuver les outils (navigateur).
- 2026-07-17 : Deux évolutions demandées par Thomas. (1) PARTENAIRES : le mur statique devient une
  BANDE DÉFILANTE automatique (marquee CSS pur, boucle 58 s, fondu aux bords par mask-image, pause au
  survol ET au focus clavier, copie du lot en aria-hidden/tabindex -1 pour la boucle, reduced-motion =
  mur statique sans doublon). Ordre d'importance tiré du Suivi_Partenaires : actifs 2026 par soutien
  cumulé décroissant (Combe, Bobinage Duclos, MBE, Savoie Transmissions, Alpes IS, F3C, Banque Populaire)
  puis anciens soutiens décroissants (Grayel, Approtech, AMS, Hexagone/SMD, Frang'Ain, Lunatik, Pompes
  Services, DMPI, Midas, Serv'EAU). (2) INSTAGRAM : les 2 posts sont des CARROUSELS (7 et 11 photos) ;
  au survol d'une tuile les autres photos du post défilent en fondu (1,1 s par photo, retour couverture,
  reset à la sortie, désactivé en reduced-motion), pictogramme carrousel façon Instagram en haut à
  gauche, aria-label enrichi. Les 16 photos de slides ont été récupérées en pleine résolution via le
  Chrome connecté (canvas CORS + presse-papiers, recette en mémoire projet) et self-hébergées en WebP
  720 q76 (~1,1 Mo au total, chargées UNIQUEMENT au premier survol, rien au chargement de la page —
  au-delà des 500 Ko de la règle mais justifié : demande explicite + lazy réel). Vérifié desktop +
  mobile 390 (ordre de la bande conforme, pause OK, diaporama avance et se réinitialise, 0 débordement,
  console propre) puis prod (~30 s : trust-band + data-slides + slides en 200, fichier Google intouché).
- 2026-07-18 : Pilote — signature identitaire dans le hero (cohérence avec l'accueil). Avant, le hero
  de l'accueil avait son emblème 3D comme ancrage visuel fort, mais le hero pilote n'avait qu'une photo,
  sans élément de marque signature. Ajout du NUMÉRO DE COURSE 47 (le vrai numéro de Thomas) en grand
  contour or, posé DERRIÈRE la photo du simulateur (z-index 0 sous la grille) : le pilote passe devant le
  chiffre, effet de profondeur type carte de pilote motorsport. Parallèle thématique voulu : l'association
  se signe par son emblème, le pilote par son numéro. Le 47 se RÉVÈLE par un balayage gauche→droite au
  chargement (clip-path inset, écho du sting où l'or « se peint »), 1,05 s. Desktop : contour or opacity
  .42 qui bleede à droite (crop racé), hauteur du hero. Mobile 375 : version plus discrète (opacity .34)
  gardée au même ancrage bas derrière la photo, le haut du hero (kicker + titre) reste propre ; le 7 peeke
  en fin sliver à droite. Pur CSS + un seul <span> texte : ZÉRO nouvel asset, poids négligeable. Respecte
  prefers-reduced-motion (pas d'animation, numéro visible d'emblée). Vérifié desktop 1280 (numéro lisible
  derrière le pilote, pas de débordement, animation jouée) + mobile 375 (haut propre, accent bas discret,
  0 débordement horizontal), console vide. Fichier Google, sitemap et section « Derniers posts » intacts.
- 2026-07-17 (soir) : Point SEO / Search Console (demande Thomas). Analyse du sitemap : le fichier est
  VALIDE (XML bien formé, 200, content-type application/xml, déclaré dans robots.txt) — le « Impossible
  de récupérer le sitemap » affiché depuis le 9 juil. est le statut GSC pas encore rafraîchi, pas un
  défaut du fichier. Fait : lastmod passés au 17/07 + resoumission du sitemap dans GSC (ligne datée du
  17 juil., relecture Google à venir). Constat clé : LES 2 PAGES SONT DÉJÀ INDEXÉES (« Cette URL est
  sur Google » pour l'accueil et pilote.html) et sortent dans les résultats (site:tpracing.github.io =
  2 résultats avec titres/descriptions propres) → le sitemap en erreur n'a rien bloqué. Réindexation
  demandée pour les 2 pages (file d'attente prioritaire) pour pousser les nouveautés (bande partenaires,
  presse, feed Insta). À revérifier dans quelques jours : statut sitemap « Réussite » + prise en compte
  des nouvelles sections dans le cache Google. Piège GSC récurrent : la barre d'inspection perd la
  saisie au clic/type → remplir l'input en JS (native setter + event input) puis Entrée.
- 2026-07-17 (suite) : Sitemap, analyse approfondie après le doute de Thomas. Le détail GSC montre
  « Dernière lecture : 17/07/2026 » → Google EST passé relire après la resoumission, mais répond
  « Impossible de lire le sitemap » (0 page). Vérification au niveau octets du fichier servi : aucun
  BOM, XML valide, 200 en application/xml, identique pour l'UA Googlebot → le fichier est parfait,
  c'est le bug connu des propriétés GSC récentes sur *.github.io (statut erroné sur sitemap valide,
  se résout seul sous quelques jours/semaines, n'affecte PAS l'indexation — preuve : les 2 pages sont
  indexées et sortent en recherche). Remède appliqué : entrée SUPPRIMÉE (menu ⋮ du détail → Supprimer,
  purge l'état en cache) puis RESOUMISE à neuf (« Sitemap envoyé », ligne du 17 juil., saisie vérifiée
  à l'écran cette fois). À revérifier d'ici ~1 semaine ; si toujours « Impossible de lire » alors que
  tout est indexé, ignorer (cosmétique).
- 2026-07-17 (nuit) : Mentions légales + confidentialité (demande Thomas, complétude légale). Analyse
  d'abord : données OFFICIELLES tirées du JOAFE via l'API journal-officiel (TPRACING (THOMAS PAPONE
  RACING), RNA W012015296, déclarée préfecture de l'Ain le 15/12/2021, JO du 21/12/2021) et du dossier
  de création sur le T7 (CR-ListeDirigeant.pdf : Patrice président, Sophie trésorière, Thomas
  secrétaire). Décisions de Thomas : directeur de la publication = Patrice Papone ; adresse = commune
  seule (01330 Lapeyrouse, protège le domicile — l'adresse complète reste publique au JO mais pas mise
  en vitrine) ; contact = email asso + LinkedIn. Audit RGPD du site : AUCUNE collecte (pas de
  formulaire/compte/analytics/cookie → pas de bandeau requis) ; seul point noir = Inter chargée depuis
  Google Fonts (IP des visiteurs transmise à Google) → CORRIGÉ : Inter v20 auto-hébergée (police
  VARIABLE, un seul woff2 latin de 48 Ko couvre 400→700), liens googleapis/gstatic retirés des 3 pages
  → le site ne fait plus AUCUNE requête tierce (vérifié via performance.getEntriesByType : 0 requête
  externe sur les 3 pages). Page mentions-legales.html dans la DA (en-tête marine + kicker damier,
  titre Korataki, sections filet or : éditeur, contact, hébergeur GitHub, propriété intellectuelle,
  données personnelles, cookies, droit applicable ; slash — jamais de tiret décoratif), lien footer
  « / Mentions légales » sur les 4 pages, entrée sitemap (priority 0.3). Vérifié local desktop + mobile
  390 (0 débordement, console propre, Inter chargée localement) puis prod (~51 s : page, woff2, sitemap
  en 200, 0 googleapis, fichier Google intouché).
- 2026-07-18 : Intro au lancement du site (demande Thomas : « faisceaux lumineux de la charte,
  mouvements de vitesse derrière le logo »). Veille préalable sur Awwwards (préloaders primés +
  recherche motorsport) : codes retenus = fond sombre + logo centré + révélation < 2 s + sortie en
  wipe net + un accent couleur fort. Réalisation en CSS pur (pas de vidéo AE : un fichier vidéo
  devrait lui-même se charger, contre-productif pour une intro instantanée ; 0 asset ajouté, le logo
  blanc existant sert de pièce centrale). Chorégraphie ~2,2 s : voile marine profond + trame carbone,
  9 faisceaux inclinés à -6° (langage du marquee) qui filent derrière le logo — or dominant, 2 blancs
  bleutés, 1 fil rouge en micro-accent, 1 halo or large flouté (« passage proche ») — queues en
  dégradé + tête claire + halo box-shadow en mode screen ; le logo blanc se « résout » (blur 10px +
  scale 1.08 → net, recette des logo stings) ; à t≈1,25 s le dernier faisceau or épais semble jaillir
  du logo ; sortie à t=1,65 s = le voile remonte avec une lèvre diagonale (même pente que les
  sections), et les reveals du hero se déclenchent à cet instant précis (gate de l'IntersectionObserver)
  pour que l'entrée se joue sous les yeux du visiteur. Garde-fous : 1 fois par session (sessionStorage,
  décision AVANT le premier rendu par script inline dans le <head> → zéro flash), jamais en
  prefers-reduced-motion, scroll verrouillé pendant l'intro (classe sur <html>), suppression du DOM
  après sortie + failsafe 4 s, page d'accueil uniquement (l'entrée du site). Vérifié en local via gel
  d'animation (Web Animations API, frames à 650/700/1250 ms — d'abord jugés trop timides, faisceaux
  musclés : queues colorées plus tôt, halos, opacités relevées, 9 traits au lieu de 7) ; cycle complet
  desktop + mobile 390 : intro jouée puis retirée du DOM, scroll rendu, hero révélé, 0 débordement,
  console propre, rechargement sans re-jeu. Prod OK, fichier Google intouché.
- 2026-07-18 (v2, retours Thomas « trop Star Wars » + « logo principal qui se place à sa position ») :
  intro refaite en « tracé de circuit » : une piste OR se dessine en zigzag (SVG pathLength 1000 +
  stroke-dashoffset, 1,5 s, double tracé fin + halo flouté) parcourue par une voiture-lumière (comète
  = groupe SVG animateMotion SMIL, rotate="auto" pour orienter la traînée, MÊME durée/bézier que le
  dessin → la comète est pile au front du tracé ; gel de test = svg.pauseAnimations()+setCurrentTime,
  les SMIL n'apparaissent PAS dans getAnimations). L'EMBLÈME 3D (embleme-3d.webp, « celui en jaune »)
  se résout au centre puis GLISSE se poser exactement à sa place dans le hero (FLIP runtime : rect
  cible mesuré après avoir révélé .hero .visuel SANS transition — sinon la mesure attrape le décalage
  du reveal —, translate+scale centre à centre, même image donc atterrissage 1:1) ; le voile reprend
  EXACTEMENT le fond du hero → fondu de sortie sans couture. ⚠️ Bug corrigé : couper l'animation de
  résolution (animation:none) faisait retomber le logo sur opacity:0 → figer opacity/filter en inline
  AVANT. Timings : tracé 0,15→1,65 s, emblème 0,55→1,15 s, glissade 1,75→2,35 s, voile 2,25→2,65 s,
  reveals du hero câblés sur la sortie. Garde-fous inchangés (1×/session, reduced-motion, failsafe).
  Vérifié frames gelées (900/950 ms) + flux réel desktop et mobile 390 (intro jouée puis retirée,
  emblème hero visible opacity 1, 0 débordement, console propre). Prod OK.
- 2026-07-18 (session marathon, demande Thomas « améliore sans limite ») : sept chantiers.
  (1) PERF IMAGES : les 14 photos affichées passent en AVIF + repli WebP via <picture> (2,1 Mo →
  1,0 Mo, −53 %), poster vidéo et collage origines en WebP, jpg remplacés purgés du dépôt (les og-*
  restent en JPEG pour les crawlers sociaux), hero-2022/hero-course morts supprimés, width/height
  recalés sur les nouvelles dimensions, preload fetchpriority=high de l'emblème (LCP accueil + pièce
  de l'intro), lightbox corrigée pour résoudre currentSrc à l'ouverture (sinon elle rate l'AVIF des
  images lazy). (2) CONTACT : section dédiée sur l'accueil avant le footer (LinkedIn or + email marine
  — .btn-blanc invisible sur fond clair, .btn-marine créé), emblème filigrane. (3) DISCIPLINES : méta
  Bebas au survol (bandeau dégradé bas de photo, toujours visible en mobile/reduced-motion) — contenus
  sourcés des posts et de la presse. (4) DIAGONALES : pente unique 2.3vw alignée sur le marquee
  (1,3 deg) au lieu du 42px fixe qui variait selon la largeur. (5) PARALLAX bande origines
  (background-position piloté au scroll, IObserver + rAF, coupé reduced-motion). (6) TEASER PILOTE :
  montage duotone sur mesure depuis IMG_3445 (frontal grille, plaque 47) — recadrage 4:5, duotone
  marine→or (colorize midpoint 150 + 12 % d'original + vignette + grain), remplace le poster Insta.
  (7) SEO : JSON-LD de l'asso enrichi des données officielles (legalName JOAFE, RNA W012015296,
  adresse commune, email, logo, président) + icônes réseaux « carte de visite » au footer pilote
  (5 SVG maison carrés biseautés or). ⚠️ Leçons infra : le T7 s'est déconnecté en plein git add -A —
  cause = hachage des 2,6 Go de rushes NON SUIVIS (« TPRacing Vidéo Site/ ») ; .gitignore complété
  (rushes + .aep + ._*) pour que ça ne se reproduise plus ; index.lock orphelin à supprimer après un
  crash. Tout vérifié en local (pictures 200, AVIF servi, lightbox, parallax, overflow 0, console
  propre) puis smoke test prod complet : 12 URL en 200, fichier Google intouché.
  RESTE AU BACKLOG (bloqué sur décisions/contenus de Thomas) : palmarès (chiffres à valider), actus
  (contenus à valider), contraste de l'or sur fond clair (question du 15/07 toujours ouverte),
  sting 1080 Insta (asset social, hors site), emblème 3D animé en hero (rendu redondant par l'intro).
- 2026-07-18 (2e salve « sans limite ») : (1) SRCSET RESPONSIVE : variantes 760 px AVIF+WebP pour les
  13 grandes images (~25 Ko l'image au lieu de ~80) avec sizes par rôle — le mobile télécharge ~3× moins,
  et même les écrans 1x en profitent ; la lightbox repasse en pleine taille explicite (sinon elle
  hériterait de la variante réduite du srcset). (2) scroll-margin-top 76 px sur les sections ancrées
  (fini le titre caché sous la nav fixe). (3) Compteurs de la bande chiffres (2021/3/1) : montée façon
  tableau de bord au premier passage (rAF + ease-out cubic, coupé reduced-motion). (4) aria-current sur
  le lien de nav actif. (5) STING CARRÉ 1080 (dernier item backlog réalisable) : les 4 pièces du logo
  reconstruites depuis logo couleur.ai (fitz zoom 20, séparation par couleur, RACING au gap, canvas 2560²
  auto-centré → placement simplifié), sting_1080.jsx adapté de sting3 (comp 1080×1080, échelle 36,6 %,
  traits de vitesse et reflet recalés), rendu AE (⚠️ le DoScript envoyé pendant le boot d'AE est avalé
  sans erreur → renvoyer une fois l'app prête ; le module de rendu FR par défaut sort directement un
  .mp4 H.264 yuv420p social-ready, 827 Ko pour 3,4 s) ; frames de contrôle vérifiées (monogramme + or
  peint + RACING balayé + reflet). Livré : Communication/Réseaux/tp_sting_1080.mp4 ; script et pièces
  archivés avec les autres stings. Prod re-smokée après chaque salve, fichier Google intouché.
- 2026-07-18 (3e salve, retours Thomas) : (1) BUG « inadmissible » du hero pilote corrigé : le reset CSS
  ne posait pas height:auto sur les img → les nouveaux attributs width/height des <picture> étiraient la
  photo du simu (1867 px de haut), gonflaient la grille align-items:end et poussaient le texte hors
  écran (reveals jamais déclenchés). Fix : `img { height: auto }` global + `picture { display: contents }`.
  Leçon retenue : passe COMPLÈTE des 4 pages (desktop + mobile + audit automatique des ratios de chaque
  image affichée vs naturel) désormais OBLIGATOIRE avant chaque push — l'audit tourne en JS dans la page.
  (2) FACEBOOK du pilote ajouté (https://www.facebook.com/thomas.pne.9/ — fourni par Thomas ; vérifié :
  pas de page « thomaspaponeracing », et le « TPRacing » à 1,6 k abonnés sur FB = Tristan Pena Racing,
  homonyme US à ne JAMAIS lier) : chip dans la rangée réseaux du hero + 6e icône carte-de-visite au
  footer (rect arrondi + f, style stroke cohérent). (3) SITE VIVANT (benchmark landonorris.com : carte
  next-race à tracé de circuit — idée notée pour la future section actus —, marquees géants, signature
  accent, motifs continus) → pack appliqué partout : LIGNE DE COURSE de progression sous la nav (3 px or,
  pointe damier, scroll passif, cachée en reduced-motion), ::selection or/marine, scrollbar marine/or,
  reveals variés (photos .frame en léger dé-zoom 1.045→1, kickers balayés en clip-path façon drapeau),
  sweep lumineux au survol des cartes partenaires/presse, marquee en pause au survol. ⚠️ Pièges notés :
  injecter du JS « avant le premier <script> » peut tomber sur le script inline du head (index) → ancrer
  sur le contenu ; le serveur local sert du cache → cache-buster ?v= pour vérifier ; scroll smooth =
  scrollY encore à 0 juste après scrollTo (mesurer en instant). Vérifié : 4 pages × desktop/mobile,
  audit ratios 0 anomalie, overflow 0, console propre, prod OK (ligne présente sur les 4 pages).
- 2026-07-18 (4e salve) : détails signalés par Thomas corrigés (vrai « f » Facebook plein dans le carré
  arrondi ; handles @thomaspaponeracing en nowrap + taille adaptative sur les 2 tuiles — index et
  pilote). Puis BENCHMARK EN FAN-OUT (workflow 4 agents parallèles : sites d'équipes F1, sites perso de
  pilotes, micro-interactions Awwwards, conversion sponsors → 32 idées, 10 retenues, toutes sourcées —
  liste ajoutée au backlog). 3 idées sans dépendance éditoriale IMPLÉMENTÉES : (1) TRANSITIONS DE PAGE
  en volet diagonal (View Transitions cross-document : @view-transition + clip-path incliné dans l'axe
  charte, logo nav morphé entre les pages via view-transition-name, coupé en reduced-motion, dégradation
  propre hors Chrome/Safari récents) ; (2) la 404 devient un TEST DE RÉACTION « lights out » : portique
  marine 5 feux rouges, allumage séquentiel, extinction aléatoire, chrono ms + verdicts (fenêtre départ
  F1 200-300 ms), détection JUMP START, accessible clavier, devise en clôture « Ce tracé ne mène nulle
  part. Le volant, lui, se transmet. » ; (3) MARQUEE ASSERVI AU SCROLL : rAF + vélocité lissée,
  cisaillement ±3,5° qui retombe par interpolation, pause au survol, l'animation CSS reste le fallback
  reduced-motion. Vérifs : jeu 404 joué (vrai départ + faux départ), marquee sondé (translateX avance,
  skew réagit), console propre, overflow 0, prod OK. ⚠️ Timers du Browser pane throttlés en arrière-plan
  → les mesures de réaction dans le pane sont faussées (~2 s), le jeu est sain.
- 2026-07-18 (5e salve, retour Thomas « les photos c'est un peu le bazar ») : SYSTÈME D'IMAGES unifié.
  (1) Héritage : fin des décalages irréguliers (12 %/5 %) et des 3 hauteurs libres → composition
  éditoriale nette : Le Mans 1980 en bandeau 16/9 pleine largeur, puis les deux photos de Patrice côte
  à côte en 4/3 strict, gouttière constante 22 px (mobile : pile en 3/2). (2) Galerie : gouttières
  égalisées (26/24) + légendes verrouillées sur une ligne (ellipsis) pour des rangées stables.
  (3) Parcours pilote : les 3 photos d'étapes passent au même 4/3 (object-fit cover) et suppression du
  hack inline max-height sur la photo simu. Ratios vérifiés au pixel (1.33/1.33/1.33 ; héritage
  428×241 + 2×203×152), overflow 0, prod OK.
- 2026-07-18 (routine, complétude PWA) : le site avait un jeu de favicons complet (posé le 10/07) mais
  aucun manifeste web, donc « ajouté à l'écran d'accueil » sur mobile donnait une icône/nom générique
  et pas de splash de marque. Ajout de `assets/site.webmanifest` (name « TPRacing — Thomas Papone Racing »,
  short_name TPRacing, display standalone, background #F6F7FC = tuile des icônes, theme_color #1E2635 marine
  = cohérent avec le meta theme-color, categories sports/motorsport, description « Le volant se transmet »).
  Pour un manifeste réellement installable il fallait une icône 512 : générée sur mesure en PIL depuis
  logo-couleur.png, assortie AU PIXEL à l'icon-192 existante (carré plein #F6F7FC, logo à 68 % de large
  centré → padding 16 %/20 %, dans la zone de sécurité maskable) — icon-512.png 30 Ko, LANCZOS net.
  Manifeste déclaré (purpose any + maskable) et lien `rel="manifest"` ajouté sur LES 4 pages (chemins
  relatifs sur index/pilote/mentions, root-relatif sur la 404). Aucun impact visuel (changement `<head>`
  + 1 asset). Vérifié local : manifeste parsé par le navigateur, 4 icônes en 200, JSON valide,
  content-type application/manifest+json, lien présent sur les 4 pages, overflow 0, console propre. Prod :
  manifeste + icône 512 en 200 (bon MIME), liens en place, fichier Google intouché. NB infra : T7 non
  monté → travail sur clone frais depuis GitHub, poussé de là (faire `git pull` sur le T7 avant la
  prochaine modif locale).
- 2026-07-18 (audit charte demandé par Thomas, puis correctif validé) : audit complet des 4 pages
  (desktop 1280, tablette 768, mobile 375) : polices 100 % conformes (Korataki titres / Bebas labels /
  Inter texte, zéro retombée sur police système), couleurs charte exactes, aucun débordement ni texte
  rogné, aucun mojibake, espaces fines avant les « : » correctes. Seul écart trouvé : 24 tirets
  cadratins « — » résiduels (titres d'onglet, og:title/og:image:alt, JSON-LD, copyright des 4 footers,
  2 phrases des mentions légales) + 1 dans un commentaire CSS — incohérents avec la règle maison
  « slashes, jamais de tiret ». Correctif validé par Thomas : les 25 « — » remplacés par « / »
  (footer désormais « © 2026 TPRacing / Thomas Papone Racing », cohérent avec « France / Mentions
  légales » juste dessous). JSON-LD revalidé, zéro tiret restant vérifié en local puis en prod sur
  les 4 pages, console propre, fichier Google intouché. Note DA consignée : sur la bande origines,
  rouge #E06450 et vert #6FBA9C (versions éclaircies des couleurs charte pour lisibilité sur marine
  sombre) — choix assumé, seul endroit où le vert apparaît.
- 2026-07-18 (retour Thomas : « le titre est sur 5 lignes ») : composition des titres reprise partout.
  Cause : Korataki est une police très large ; dans les colonnes de grilles (hero 2 colonnes, section
  partenaires), les grands titres n'avaient pas la place de poser deux mots par ligne → empilement
  1 mot/ligne (le hero faisait 4 lignes en desktop, le h2 partenaires 5 lignes à 1024 et sur mobile).
  Correctifs, sans changer aucun texte : (1) HERO : « Le volant / se transmet » sur 2 lignes forcées
  (groupes insécables .hl + <br>), taille calibrée sur la ligne la plus large (« SE TRANSMET » ≈ 13,3×
  la taille de police) : min(3.25vw, 2.5rem) en 2 colonnes, min(6.2vw, 2.5rem) en 1 colonne ; grille
  élargie 1.22fr/.78fr ; l'emblème 3D absorbe le reste (max-width:100%, ~360px à 1680). Le nowrap fixe
  le min-content du track → le layout s'auto-ajuste, zéro débordement possible. (2) PARTENAIRES :
  h2 en 3 groupes insécables (« Des partenaires / embarqués / dans l'histoire »), min(2.4vw, 2rem) /
  mobile min(4.7vw, 2rem). (3) PILOTE : titre progression en 3 groupes insécables + h2 mobile
  min(4.75vw, 1.5rem). (4) MENTIONS : mots longs français (« confidentialité », « intellectuelle »)
  bornés (h1 min(4.6vw, 1.7rem) sous 560, h2 min(5vw, 1.05rem) sous 360). (5) GLOBAL : h2 mobile
  min(5.8vw, 1.5rem) (⚠️ déclaré APRÈS la règle générale h2, sinon la cascade l'écrase) + règle
  utilitaire .hl { white-space: nowrap }. Vérifs : audit programmatique des ~40 titres × 8 largeurs
  (320→1680) × 4 pages via iframes = zéro empilement, zéro débordement ; captures visuelles hero
  desktop/mobile + partenaires desktop/mobile. Pièges outillage consignés : le Browser pane ne peint
  plus quand il est masqué (visibilityState hidden → transitions gelées, captures blanches — re-fronter
  l'onglet) ; Chrome headless --window-size=375 clampe la fenêtre à ~500px (captures mobiles fausses) ;
  les sections en vh s'étirent dans les captures pleine hauteur ; le serveur local sert la CSS en cache
  dans les iframes (recharger avec un ?fresh).
- 2026-07-18 (retour Thomas : « partout pareil, certains trop gros ou trop longs, reformuler si besoin ») :
  SYSTÈME TYPOGRAPHIQUE UNIFIÉ + reformulations. Constats de l'inventaire (mesures réelles, 4 pages) :
  h1 pilote à 75 px contre 40 px au hero accueil ; h2 partenaires à 31 px contre 38 px ailleurs (rustine
  de la veille) ; « Une histoire de famille, un projet de course » rendu sur 4 lignes ; kickers de 31 et
  34 caractères sur 2 lignes en mobile. Décisions : (1) UNE échelle h2 partout : clamp(1.4rem, 2.7vw,
  2.15rem), soit 34 px desktop / 22 px mobile, toutes sections et toutes pages (rustines .h2-part et
  override pilote supprimées ; l'échelle utilitaire de la page légale reste propre à cette page) ;
  (2) h1 pilote aligné : clamp(2.1rem, 4vw, 3.2rem) → 51 px desktop, 34 px mobile (⚠️ min() sans
  plancher = 15 px en mobile, attrapé à la vérif visuelle) ; (3) kickers compacts en mobile (.95rem,
  letter-spacing .22em → 1 ligne) ; (4) REFORMULATIONS (panel de 3 rédacteurs + juge, gagnants posés) :
  « Une histoire de famille, un projet de course » → « La piste en héritage » ; « Des partenaires
  embarqués dans l'histoire » → « Roulez avec nous » ; « Une progression construite étape par étape »
  → « Étape par étape » ; kicker pilote « Pilote et co-fondateur de TPRacing » → « Pilote /
  Co-fondateur » (secondes options gardées en réserve : « Père et fils, même piste » / « Entrez dans
  l'histoire » / « Aucun raccourci » / « Pilote / N°47 »). Contrainte géométrique documentée : dans les
  demi-colonnes, une ligne de titre Korataki tient ~13 caractères max — les titres visent désormais
  ≤ 2 lignes de ≤ 13 caractères. Vérifs : audit 4 pages × 8 largeurs (empilement, débordement, taille
  planchère) = OK partout ; h2 mesurés identiques (34,4 px) sur accueil ET pilote ; captures desktop
  (accueil sections + pilote hero/parcours) et mobile (hero pilote, kicker 1 ligne). En ligne.
- 2026-07-18 (précision Thomas) : le nom officiel s'écrit avec un TIRET COURT « - » : « TPRacing -
  Thomas Papone Racing ». Ce qui est banni, c'est le tiret cadratin « — » décoratif, pas le trait
  d'union. Appliqué : les 4 <title>, og:title/twitter:title, og:image:alt, JSON-LD (name +
  affiliation), manifeste PWA (qui portait encore un « — » oublié) et les 4 footers copyright
  passent au « - » (18 remplacements). Le slash « / » reste UNIQUEMENT élément graphique du site
  (kickers, dates, légendes, « France / Mentions légales »). Vérifié : 0 cadratin sur tout le site,
  manifeste JSON valide, prod OK.
