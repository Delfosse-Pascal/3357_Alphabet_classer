# Cabinet de minéralogie fluorescent — site hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3357_Alphabet_classer »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3357_Alphabet_classer/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 99 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Galerie statique, **100 % hors-ligne**, des collections d'alphabets animés et de la
musique libre de **Pascal Delfosse**. Aucun framework, aucun serveur : du HTML/CSS/JS
pur qui s'ouvre directement depuis le système de fichiers (`file://`).

Thème visuel **017 — Cabinet de minéralogie fluorescent** : noir profond, violet UV,
vert fluorescent, cyan et orange minéral, comme des pierres qui s'allument sous lampe UV.

---

## 1. Ouverture locale

**Double-cliquez sur `index.html`** (à la racine). C'est tout.

Le site fonctionne sans connexion Internet. Les ressources distantes (feuille de style,
favicon, script d'enrichissement social) ne sont qu'un **bonus** : si elles sont
injoignables, elles échouent en silence (`onerror="this.remove()"`) et la page reste
entièrement fonctionnelle grâce au CSS et au JavaScript **inline** présents dans chaque page.

---

## 2. Structure du site

```
/
├── index.html                       ← Accueil : hub vers les 100 collections
├── README.md                        ← ce fichier
├── _menu_targets.json               ← (NON livré) mémoire du mapping menu, préfixe « _ »
│
├── image/
│   ├── Alphabet_001/index.html      ← galerie (26 lettres a–z)
│   ├── Alphabet_002/index.html
│   ├── …
│   ├── Alphabet_054/index.html      ← 28 médias (lettres + 2 visuels)
│   ├── …
│   ├── Alphabet_090/
│   │   ├── index.html               ← page 1 (50 médias)
│   │   └── page-2.html              ← page 2 (reste)  ← pagination > 50
│   ├── …
│   └── Alphabet_099/index.html + page-2.html
│
└── musique/
    ├── index.html                   ← lecteur audio (sert aussi de fenêtre « Musique »)
    ├── Musique (1).mp3
    ├── …
    └── Musique (7).mp3
```

- **99 dossiers** `Alphabet_NNN` → une galerie chacun.
- **10 dossiers paginés** (`Alphabet_090` à `Alphabet_099`, 61–62 visuels PNG chacun) :
  scindés en pages de **50 médias** maximum, avec navigation
  *« ‹ Précédent · 1 2 · Suivant › »* (la page courante est non-cliquable, surlignée).

---

## 3. Fonctionnalités

### Trois menus (toujours présents, centrés horizontalement)

1. **Menu principal** (`nav.main-menu`) — 11 entrées vers le site en ligne de Pascal
   Delfosse, chacune `target="_blank"`. Cibles **vérifiées HTTP 200** (voir §5).
2. **Menu social** (`nav.social-menu`) — Pinterest · Flickr · Tumblr · X · YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 commandes :
   - **Musique** — bouton multicolore animé ; ouvre `musique/index.html` dans une
     **fenêtre séparée** (`480×380`, redimensionnable). L'audio continue pendant la
     navigation (fenêtre nommée `lecteurMusique`, réutilisée).
   - **Police** — cycle **5 polices** (Special Elite → Courier → Georgia → Trebuchet →
     Verdana), persistant via `localStorage["font-idx"]`. Le bouton affiche la police courante.
   - **Accueil** — lien relatif vers l'accueil racine.
   - **Mode clair / sombre** — bascule `data-theme`, persistant via `localStorage["theme"]`.

> Le centrage des trois menus est verrouillé en **trois couches** (CSS `!important`,
> attribut `style=""` inline, JavaScript one-shot au chargement) — vérifié à 0 px d'écart
> du centre sur l'accueil et les galeries.

### Galeries

- Grille adaptative `repeat(auto-fill, minmax(180px, 1fr))`.
- Sous chaque média : **nom du fichier**, **taille** (Ko/Mo) et **dimensions** (L×H).
- **Lightbox** plein écran : clic sur une vignette pour agrandir, **flèches ←/→** pour
  naviguer, **Échap** pour fermer.
- Chaque page possède une **mise en page distincte** (forme des tuiles, dégradé d'en-tête,
  motif de fond varient de façon déterministe selon le dossier — jamais deux pages identiques).

### Musique

- 7 lecteurs HTML5 natifs, `preload="none"` (économie de bande passante).

### Accessibilité / lisibilité

- Contraste texte/fond **conforme WCAG AA** en thème clair **et** sombre
  (toutes les paires principales ≥ 4.5:1 pour le texte normal, ≥ 3:1 pour les éléments d'UI ;
  ratio minimum mesuré : **5.39:1**).
- `prefers-reduced-motion` respecté (animations coupées si demandé).

---

## 4. Notes sur les ressources externes (échec silencieux)

Injectées dans le `<head>` de chaque page, toutes tolérantes à la panne :

| Ressource | Rôle | Verdict de l'audit pré-flight |
|-----------|------|-------------------------------|
| `style.css` | habillage du menu social (icônes, dégradé) | **conservée** — mais le CSS inline reprend la main sur les couleurs critiques (`!important`) pour garantir le contraste du thème minéralogie. |
| `script.js` | icônes SVG + effet *ripple* sur le menu social | **conservée** — n'altère ni `header`, ni `nav.main-menu`, ni `toolbar`. Son `MutationObserver` est borné (garde `dataset.socialEnhanced`). Effet de bord cosmétique : réécrit `document.title`. |
| `basedusite.css` | stylait l'ancien menu `.menu` | **conservée mais inerte** — l'élément `.menu` n'existe pas ici. |
| `menu.js` | injectait un menu via `header.innerHTML = …` | **EXCLUE** — destructrice (réécrit le `<header>`/barre d'outils) et URL périmées. Le menu est reproduit en **HTML inline** à la place. |

Si `filedn.eu` est bloqué ou hors-ligne, toutes ces ressources disparaissent sans erreur
et le site reste pleinement opérationnel.

---

## 5. Menu principal — table de mapping vérifiée

Cibles résolues depuis le catalogue canonique `index_links.js` (613 entrées) et **vérifiées
HTTP 200** le **2026-06-04**. Mémorisées dans `_menu_targets.json` pour les rebuilds.

| Label menu | URL retenue | HTTP | Source du mapping |
|------------|-------------|:----:|-------------------|
| Accueil | `…/index.html` | 200 | racine |
| Menu Rapide | `…/proget/index.html` | 200 | match `index_links.js` *(cible réelle trouvée — remplace le « fallback racine » prévu au prompt)* |
| Aleatoire | `…/sitealeatoire/index.html` | 200 | match `index_links.js` |
| Mes Bannieres | `…/Les_Bannieres_De_Pascal/index.html` | 200 | match `index_links.js` (hub *De_Pascal*) |
| Musique Pascal | `…/La_Musique_Libre/index.html` | 200 | match `index_links.js` |
| Menu Sociaux | `…/menusociaux/index.html` | 200 | match `index_links.js` |
| Mon Arts | `…/Les_Toiles_De_Pascal/index.html` | 200 | match `index_links.js` (hub *De_Pascal*) |
| Video en ligne | `…/Video_En_Ligne/index.html` | 200 | match `index_links.js` |
| Clips Video | `…/clipenligne/index.html` | 200 | match `index_links.js` |
| Folie De Pascal | `…/Index_De_Folie_De_Pascal/index.html` | 200 | match `index_links.js` |
| Illution Optique | `…/300_illusions_Optiques/index.html` | 200 | match `index_links.js` |

*(Préfixe commun : `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/`)*

**11 / 11 entrées raccordées, aucun fallback nécessaire.**

---

## 6. Récapitulatif chiffré

| Élément | Quantité |
|---------|---------:|
| Collections (galeries d'images) | **99** |
| Galerie musicale | **1** |
| Médias indexés (3023 images + 7 audio) | **3030** |
| Pages HTML produites | **111** |
| — dont accueil racine | 1 |
| — dont galeries d'images | 109 |
| — dont page musique | 1 |
| Dossiers paginés (> 50 médias) | **10** |
| Entrées du menu principal raccordées | **11 / 11 (HTTP 200)** |

---

*Aucun dossier de curseurs (`.cur` / `.ani`) n'est présent dans cette arborescence ;
la section « instructions curseurs » est donc sans objet.*
