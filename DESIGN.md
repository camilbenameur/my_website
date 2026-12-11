# DESIGN : camilbenameur.com, « Le flux »

Site portfolio statique en Astro : tout le texte est dans le HTML. Le contenu est dans `src/data/`, les contrôles mécaniques dans `scripts/check-content.mjs`.

## Concept

```
Idée :        Le site se lit comme un terminal. Au premier écran, le profil arrive en flux comme la
              réponse d'un LLM, lu champ par champ, coupé, puis réparé.
Métaphore :   Le terminal et la sortie en flux d'un modèle de langage.
Signature :   Un JSON qui arrive par morceaux : chaque champ complet s'allume d'une coche.
              Les quatre dernières lignes sont coupées en plein mot, puis réparées, chacune avec ses
              propres caractères de fermeture (`"]`, `" }`, `" }]`, `"]}`).
Émotion :     Le calme d'un terminal qui répond, avec un clin d'œil de bidouilleur.
Verbe :       Taper, puis exécuter.
Capture :     Le titre en clair à gauche, le terminal du flux réparé à droite.
```

Le concept se retrouve jusqu'au bout du site :
- chaque section est une commande et sa sortie (`ls -l realisations/`, `git log --parcours`, `cat competences.toml`, `cat ROADMAP.md`, `ls -t blog/`, `./contact.sh`) ;
- un vrai petit shell (camsh, `src/terminal/`) s'ouvre avec la touche `/` : `ls`, `cd`, `cat`, `grep`, `tree`, `find`, `jq`, `git log`, pipes, `&&`, variables, jokers, complétion par Tab, historique. Ses fichiers, en lecture seule, sont le contenu du site (`fs.ts` les fabrique à partir de `src/data`). `heal` et `stream --heal` y réparent pour de vrai du JSON coupé, et Ctrl+C coupe le flux en cours. Le shell n'est chargé qu'à la première ouverture (environ 57 ko non compressés), pas avec la page ;
- la page 404 répond `bash: cd: … No such file or directory` ;
- le pied de page se ferme sur `exit`.

## Système

- **Couleurs** (`src/styles/tokens.css`, contrastes sur le fond en commentaire). Sombre uniquement.
  - Fond `#0B0D11`, encre `#E7E9EE`.
  - Codes ANSI à rôle fixe :
    - vert `#7BE0A4` : invite, réussite, action principale ;
    - bleu `#8AB4FF` : chemins, liens, réalisations en entreprise ;
    - jaune `#E5C07B` : privé ;
    - magenta `#E8A0D0` : réparation ;
    - rouge `#FF8A8A` : erreurs et coupure ;
    - gris : prévu.
- **Polices.** Geist (texte et titres) et JetBrains Mono (le terminal), auto-hébergées, latin, préchargées. Ce sont les polices du blog, qui reste ainsi de la même famille. Les glyphes absents du sous-ensemble latin (flèches, coches) sont dessinés en SVG.
- **Grille.** 12 colonnes, une gouttière fluide, un pas vertical de 8 px. Chaque section a sa propre famille de mise en page :
  - premier écran en 6 / 6 ;
  - liste d'index en pleine largeur ;
  - en-tête collant et journal git ;
  - un fichier TOML en deux colonnes inégales ;
  - une fenêtre ROADMAP décalée ;
  - une liste éditoriale ;
  - un formulaire en fenêtre.
- **Formes.** Fenêtres à 12 px de rayon, boutons à 8 px, pastilles à 6 px.
- **Mouvement**.
  - Les entrées décélèrent, sur `cubic-bezier(0.22, 1, 0.36, 1)`.
  - Les retours de survol durent de 160 à 240 ms.
  - Une seule horloge, le ticker GSAP. Lenis gère le défilement, avec `anchors: false` et un seul gestionnaire de liens d'ancre (`src/engine/anchors.ts`).
- **Survols, un traitement par rôle.**
  - Lignes de liste : vidéo inverse, et un `›` arrive.
  - Navigation : un soulignement tapé en six pas.
  - Boutons : le remplissage déborde de gauche à droite, et la touche glisse d'un cran.
  - Articles : le titre se souligne, la date glisse.
  - Liens dans le texte : le soulignement s'épaissit.
  - Liens qui mènent ailleurs (« Tous les articles », articles liés, fil d'Ariane) : la flèche avance d'un cran, ou recule pour le retour.
- **Sorties de commande** (`src/motion/sections.ts`, `[data-print]`). Quand une commande de section est tapée, sa sortie s'imprime dans le langage du héros, avec un geste par section, déclenché une fois par un IntersectionObserver. Seuls `transform`, `opacity` et `clip-path` bougent, et rien n'est caché sans JavaScript ni sous mouvement réduit.
  - `ls -l` : le nom est tapé, l'étiquette de statut s'allume en trois pas, les colonnes suivent.
  - `git log` : le hash est tapé d'abord, le point se pose, la branche SRI se dessine, puis le texte ; `HEAD` arrive après le premier commit.
  - `cat competences.toml` : le TOML se remplit clé par clé (clé tapée, puis valeurs) ; le vide laissé à gauche est rempli par les `~` de vim.
  - `cat ROADMAP.md` : les cases `- [ ]` s'impriment l'une après l'autre, un curseur attend sur la ligne suivante (cinq clignotements, puis fixe).
  - `ls -t blog/` : le filet de la ligne se trace, la date est tapée, le titre suit.
  - `./contact.sh` : les invites du formulaire montent l'une après l'autre.
- **Repos.** Les quatre dernières lignes du flux (les « slots ») continuent de s'écrire, chacune à son rythme, si bien que plusieurs s'écrivent en même temps : une ligne efface sa valeur, en écrit une autre (des compétences vraies, tirées des deux premiers tableaux de `skills.ts`, et des projets prévus pour la dernière), s'arrête en plein mot ou juste après, puis se referme ; chaque caractère ajouté s'allume avec le crochet ou le guillemet qu'il ferme. Chaque ligne réserve la place de sa plus longue valeur (CLS 0 de 320 à 1440 px). La boucle s'arrête hors écran, sur un onglet caché et avec le bouton « pause » (WCAG 2.2.2). Le curseur clignote, et le bouton « relancer » rejoue tout le flux. Les pages intérieures (projets, mentions, 404) restent immobiles au repos, par choix : ce sont des pages de lecture, et leurs survols et la transition portent le mouvement.

## Choix

| Sujet | Décision |
|---|---|
| Thème | Sombre uniquement, thème complet vérifié AA, `color-scheme: dark`. La bascule clair/sombre de l'ancien site est retirée. |
| Langues | FR par défaut (`/`), EN sous `/en/`, avec `hreflang` et une URL par langue. |
| Mesure d'audience | Aucune. Aucun cookie. |
| Impression | `@media print` masque l'en-tête, le pied, le flux et les animations. |
| Hors ligne | Pas de service worker. |
| Élément partagé | Oui : le nom d'un projet passe de sa ligne à la page projet (FLIP dans `src/motion/setup.ts`). |
| Loader | Non. L'arrivée, c'est le flux du premier écran (1,2 s au plus, première peinture immédiate). Un écran d'attente retarderait la lecture d'un recruteur. |
| Pages légales | Mentions légales et confidentialité (`/mentions/`), liées dans le pied de chaque page. |
| Formulaire | FormSubmit : en AJAX avec JavaScript, en POST classique sans, avec un champ piège et la mention RGPD sous le formulaire. |
| Raccourcis | `/`, g, b, c. Ils peuvent être désactivés (bouton en pied de page, ou `raccourcis off`), comme le demande le critère WCAG 2.1.4. |

## Test de banalité

Le risque, c'est le thème « terminal de développeur » vu cent fois. Les corrections :
- la signature est un vrai objet de données, qui fait ce que fait la bibliothèque go-llm-stream ;
- chaque statut (entreprise, public, privé, prévu) a sa couleur et sa forme dans tout le site, et rien de prévu n'est présenté comme fait ;
- le titre et le chapô sont en clair : le terminal accompagne le texte, il ne le remplace pas.

## Ajouter un projet

Une entrée dans `src/data/projects.ts`. Quand une spec devient un projet en ligne, retire-la de `planned`, ajoute-la à `projects` avec le statut `public` et son lien `href`, et ajoute `page` si elle mérite sa page. `npm run build` vérifie les règles mécaniques (`scripts/check-content.mjs`).
