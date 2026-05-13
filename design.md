# DESIGN.md — Synapplink

> **Identité visuelle, charte graphique & design system**
> Application mobile + Landing page + Back-office administration
> *Excellence in Motion*

---

## 🎯 1. Philosophie de marque

### Positionnement
**Synapplink** est une marque **premium, technologique et humaine**. Elle évoque :
- La **connexion** (synapses, liens neuronaux)
- Le **mouvement** et la **fluidité** (transformation, opportunité)
- L'**intelligence augmentée** (IA, précision)
- L'**excellence** professionnelle

### Tonalité visuelle
| Trait | Description |
|---|---|
| **Sombre & sophistiqué** | Backgrounds noirs/anthracites premium |
| **Énergique** | Orange vif comme signal de dynamisme et d'action |
| **Métallique** | Argent brossé pour le côté technologique et précieux |
| **3D & profondeur** | Reliefs, ombres, lumières — sensation de matière |
| **Pixelisation subtile** | Évocation du digital, transition matière → code |

### Mots-clés créatifs
*Connexion · Synapse · Mouvement · Excellence · Précision · Lumière · Métal · Énergie · Tech · Humain*

---

## 🎨 2. Logo & Symbole

### 2.1 Le mot-symbole
**Synapplink** — wordmark en deux teintes :
- `Syn` et `link` en **argent brossé / blanc**
- `Appp` (le centre, accentué) en **orange vif**
- Effet de **pixelisation/dispersion** sur le `p` final (signature digitale)
- Construction 3D avec ombres portées orangées

### 2.2 L'icône (emblème)
- Symbole stylisé évoquant une **synapse** ou un **point de connexion en Y**
- Trois nodules reliés par des branches fluides
- Versions :
  - Argent sur fond orange (icône principale)
  - Argent sur fond noir
  - Monochrome blanc / monochrome noir

### 2.3 Combinaisons autorisées

| Configuration | Usage |
|---|---|
| **Logo horizontal** (icône + wordmark à droite) | À PRIVILÉGIER — usage principal |
| **Logo centré vertical** (icône au-dessus du wordmark) | À utiliser avec modération, lorsque le centrage est nécessaire ou l'espace horizontal est limité |
| **Icône isolée** (emblème seul) | Cas spécifiques où l'icône suffit à représenter la marque (favicon, app icon, avatar social) |
| **Wordmark seul** | Footer, signature email, contextes textuels |

### 2.4 Espace de sécurité
> L'espace de sécurité est la zone entourant le mot-symbole et l'icône qui doit rester exempte de tout autre élément graphique.

**Règle** : maintenir un espace de sécurité **égal à la largeur de l'icône** autour du logo (horizontal et vertical).

```
┌──────────────────────────────┐
│  [X]                    [X]  │   ← X = largeur de l'icône
│         ╔═════════╗          │
│         ║  LOGO   ║          │
│         ╚═════════╝          │
│  [X]                    [X]  │
└──────────────────────────────┘
```

### 2.5 Tailles minimales
- **Print** : icône ≥ 8mm de haut
- **Digital** : icône ≥ 32px de haut
- **App icon** : 1024×1024 px (iOS), 512×512 px (Android)
- **Favicon** : 32×32 px (avec version SVG vectorielle)

### 2.6 Interdits
- ❌ Ne pas déformer le logo (étirement, compression)
- ❌ Ne pas modifier les couleurs hors de la charte
- ❌ Ne pas appliquer d'effets non prévus (drop shadow externe, contour, néon)
- ❌ Ne pas placer sur des fonds qui réduisent la lisibilité
- ❌ Ne pas re-créer ou approximer le logo

---

## 🌈 3. Palette de couleurs

### 3.1 Couleurs primaires

| Couleur | HEX | RGB | Usage |
|---|---|---|---|
| **Synapse Orange** | `#FF6D29` | `255, 109, 41` | Couleur signature, CTA, accents, énergie |
| **Earth Brown** | `#453027` | `69, 48, 39` | Backgrounds chaleureux, transitions |
| **Deep Black** | `#161316` | `22, 19, 22` | Background principal, profondeur |
| **Silver Grey** | `#BABABA` | `186, 186, 186` | Texte secondaire, métal |
| **Pure White** | `#FFFFFF` | `255, 255, 255` | Texte principal, contraste max |

### 3.2 Variations & nuances suggérées

```
ORANGE
─ FF6D29  (primary)
─ FF8347  (hover, lighter)
─ E55A1A  (active, darker)
─ FFB58B  (subtle, light bg)
─ FFEDE0  (very light tint)

NEUTRES
─ 0B0A0B  (deepest black)
─ 161316  (background main)
─ 1F1A1E  (surface)
─ 2A2528  (elevated surface)
─ 453027  (warm brown)
─ 6E6168  (muted text)
─ BABABA  (silver)
─ E5E5E5  (subtle white)
─ FFFFFF  (pure white)

SÉMANTIQUES
─ Success  : #10B981
─ Warning  : #F59E0B
─ Error    : #EF4444
─ Info     : #3B82F6
```

### 3.3 Combinaisons recommandées

| Combinaison | Usage |
|---|---|
| Orange `#FF6D29` sur Black `#161316` | Hero, CTA principal, signal fort |
| White `#FFFFFF` sur Black `#161316` | Texte principal en mode sombre |
| Silver `#BABABA` sur Black `#161316` | Texte secondaire mode sombre |
| Black `#161316` sur Orange `#FF6D29` | CTA inversé, badges |
| White sur Brown `#453027` | Sections de transition chaleureuses |

### 3.4 Accessibilité
Tous les couples texte/fond doivent respecter **WCAG 2.1 AA** :
- Texte normal : ratio ≥ 4.5:1
- Texte large (≥ 18pt) : ratio ≥ 3:1
- Le couple `#FFFFFF` sur `#161316` est largement conforme (ratio ~17:1) ✅
- Le couple `#FF6D29` sur `#161316` doit être réservé aux titres/icônes ; pour le corps de texte, utiliser blanc ou silver

---

## 🔤 4. Typographie

### 4.1 Famille principale
**Neue Montreal** — sans-serif moderne et géométrique
- Regular (400)
- Medium (500)
- Semibold (600)

> 🔧 Si Neue Montreal n'est pas accessible (licence), fallback recommandés :
> **Inter**, **General Sans**, **Manrope**, **Satoshi**

### 4.2 Hiérarchie typographique

#### Web / Landing page

| Niveau | Taille (desktop) | Taille (mobile) | Weight | Line-height | Usage |
|---|---|---|---|---|---|
| **Display** | 72px | 48px | Semibold 600 | 1.05 | Hero titles |
| **H1** | 56px | 36px | Semibold 600 | 1.1 | Titres de page |
| **H2** | 40px | 28px | Semibold 600 | 1.2 | Titres de section |
| **H3** | 28px | 22px | Medium 500 | 1.3 | Sous-sections |
| **H4** | 22px | 18px | Medium 500 | 1.4 | Cards titles |
| **Body Large** | 18px | 16px | Regular 400 | 1.6 | Lead paragraphes |
| **Body** | 16px | 15px | Regular 400 | 1.6 | Texte courant |
| **Body Small** | 14px | 13px | Regular 400 | 1.5 | Notes, légendes |
| **Caption** | 12px | 11px | Medium 500 | 1.4 | Labels, tags |
| **Overline** | 12px | 11px | Medium 500 + uppercase + 0.1em letter-spacing | 1.4 | Eyebrow titles |

#### App mobile

| Niveau | Taille | Weight | Usage |
|---|---|---|---|
| **Title 1** | 32px | Semibold | Page titles |
| **Title 2** | 24px | Semibold | Section titles |
| **Title 3** | 20px | Medium | Subsections |
| **Headline** | 17px | Semibold | List headers |
| **Body** | 16px | Regular | Texte courant |
| **Callout** | 15px | Regular | Mise en avant |
| **Subhead** | 14px | Medium | Labels |
| **Footnote** | 13px | Regular | Notes |
| **Caption** | 12px | Regular | Métadonnées |

### 4.3 Règles d'usage
- **Pas de Light** (300) : trop fragile sur fonds sombres
- **Pas de Bold** (700+) : Semibold suffit, évite la lourdeur
- **Letter-spacing** :
  - Display & H1 : `-0.02em` (resserré, premium)
  - Body : `0` (normal)
  - Overline / Caps : `+0.1em`
- **Texte en majuscules** : uniquement pour les overlines, badges, tags courts
- **Italique** : à éviter, sauf citations
- **Maximum line-length** : 65–75 caractères pour le texte long

---

## 🧱 5. Système de grille & espacement

### 5.1 Grille
- **Desktop** : 12 colonnes, gutter 24px, max-width 1280px
- **Tablet** : 8 colonnes, gutter 16px
- **Mobile** : 4 colonnes, gutter 16px, padding 20px

### 5.2 Échelle d'espacement (base 4px)

| Token | Valeur | Usage |
|---|---|---|
| `space-0` | 0px | Pas d'espace |
| `space-1` | 4px | Très serré |
| `space-2` | 8px | Compact |
| `space-3` | 12px | Petit |
| `space-4` | 16px | Standard |
| `space-5` | 20px | Confortable |
| `space-6` | 24px | Sections internes |
| `space-8` | 32px | Entre composants |
| `space-10` | 40px | Entre groupes |
| `space-12` | 48px | Entre sections (mobile) |
| `space-16` | 64px | Entre sections (desktop) |
| `space-20` | 80px | Larges respirations |
| `space-24` | 96px | Très larges sections |

### 5.3 Border-radius

| Token | Valeur | Usage |
|---|---|---|
| `radius-none` | 0px | Tableaux |
| `radius-sm` | 4px | Tags, petits éléments |
| `radius-md` | 8px | Inputs, boutons standards |
| `radius-lg` | 12px | Cards |
| `radius-xl` | 16px | Modales, large cards |
| `radius-2xl` | 24px | Hero blocks |
| `radius-pill` | 9999px | Boutons pill, badges, switches |
| `radius-full` | 50% | Avatars, icônes circulaires |

### 5.4 Ombres

```css
/* Mode sombre — ombres orangées subtiles */
--shadow-sm:  0 1px 2px rgba(255, 109, 41, 0.05);
--shadow-md:  0 4px 12px rgba(0, 0, 0, 0.4);
--shadow-lg:  0 12px 32px rgba(0, 0, 0, 0.5);
--shadow-xl:  0 24px 48px rgba(0, 0, 0, 0.6);
--shadow-glow: 0 0 32px rgba(255, 109, 41, 0.3);   /* halo orange */
```

---

## 🧩 6. Composants UI (Design System)

### 6.1 Boutons

#### Primary
- Fond `#FF6D29` / Texte `#FFFFFF`
- Border-radius : `pill` (9999px) ou `md` (8px)
- Padding : 14px 28px (large), 10px 20px (medium), 8px 16px (small)
- Hover : `#FF8347` + élévation `shadow-glow`
- Active : `#E55A1A`
- Disabled : opacité 40% + cursor not-allowed

#### Secondary
- Fond transparent / Border `#FFFFFF` 1px / Texte `#FFFFFF`
- Hover : fond `rgba(255,255,255,0.08)`

#### Ghost
- Fond transparent / Texte `#FF6D29`
- Hover : fond `rgba(255,109,41,0.1)`

#### Destructive
- Fond `#EF4444` / Texte `#FFFFFF`

### 6.2 Inputs

- Fond `#1F1A1E` ou transparent avec border `#2A2528`
- Border-radius : `md` (8px)
- Padding : 14px 16px
- Font-size : 16px (évite le zoom iOS)
- Focus : border `#FF6D29` + glow subtil
- Error : border `#EF4444`
- Placeholder : `#6E6168`
- Label flottant ou au-dessus (selon contexte)

### 6.3 Cards

```
┌──────────────────────────────┐
│  Background: #1F1A1E         │
│  Border: 1px #2A2528         │
│  Radius: 16px (xl)           │
│  Padding: 24px               │
│  Hover: border #FF6D29       │
│         + shadow-lg          │
└──────────────────────────────┘
```

### 6.4 Badges & tags
- Background : `rgba(255,109,41,0.15)` / Texte : `#FF6D29`
- Border : 1px `rgba(255,109,41,0.3)`
- Padding : 4px 12px
- Border-radius : `pill`
- Font-size : 12px Medium

### 6.5 Avatars
- Forme : cercle parfait
- Tailles : 24, 32, 40, 48, 64, 96, 128 px
- Border : 2px `#161316` (séparation visuelle)
- Halo de présence (online/offline) : pastille `#10B981` / `#6E6168`

### 6.6 Navigation

#### Bottom navigation (app mobile)
- Hauteur : 72px (+ safe area)
- Background : `#161316` avec léger blur
- Icônes inactives : `#BABABA`
- Icône active : `#FF6D29` + indicateur (point ou barre supérieure)
- Animation : scale + fade

#### Top app bar
- Hauteur : 56px
- Background : `#161316`
- Title : H4 / Medium
- Actions : icônes 24px

### 6.7 Modales / Bottom sheets
- Background : `#1F1A1E`
- Border-radius top : 24px
- Drag handle : barre `#6E6168` 36×4px
- Backdrop : `rgba(0,0,0,0.6)` + blur 8px

### 6.8 Toasts / Notifications
- Position : top (web), bottom (mobile)
- Background : `#1F1A1E` avec border colorée selon type
- Icon + message + bouton fermer
- Auto-dismiss : 4 secondes

### 6.9 Loaders
- Spinner orange `#FF6D29`
- Progress bar : barre orange sur fond `#2A2528`
- Skeleton : shimmer `#1F1A1E` → `#2A2528`

### 6.10 Star rating (notation 5 étoiles)
- Étoile vide : `#6E6168`
- Étoile pleine : `#FF6D29`
- Hover (interactive) : preview avec effet de survol
- Demi-étoile autorisée

### 6.11 Match score (cœur du produit)
Composant signature affichant le **% de matching IA** :
- Cercle de progression circulaire
- Couleur dégradée selon score :
  - 0–40% : `#EF4444` (rouge)
  - 41–70% : `#F59E0B` (ambre)
  - 71–90% : `#FF6D29` (orange Synapplink)
  - 91–100% : gradient `#FF6D29 → #FFB58B` + glow
- Animation au chargement (compteur + remplissage)

---

## 🖼️ 7. Iconographie

### 7.1 Style d'icônes
- **Linéaire** (stroke 1.5–2px) en mode standard
- **Filled** pour les états actifs ou icônes signature
- **Coins arrondis** (cohérence avec le logo)
- Taille standard : 24×24 px, viewbox 0 0 24 24

### 7.2 Bibliothèques recommandées
- **Lucide** (recommandé, libre, cohérent, large)
- **Phosphor Icons** (très complet, multi-styles)
- **Heroicons** (si stack Tailwind)

### 7.3 Couleurs icônes
- Default : `#BABABA`
- Hover / Active : `#FFFFFF` ou `#FF6D29`
- Disabled : `rgba(186,186,186,0.4)`

---

## 📸 8. Photographie & illustrations

### 8.1 Style photo
- **Ambiances chaleureuses** : éclairages orangés, scènes professionnelles authentiques
- **Vrais professionnels** en situation (collaboration, échange, expertise)
- **Diversité** : représentation inclusive (genres, origines, âges, tenues)
- **Filtres** : légère teinte chaude, contraste maîtrisé, pas de saturation excessive
- **Pas de stock photo générique** (sourires forcés, mises en scène artificielles)

### 8.2 Traitement
- Possibilité d'overlay orange semi-transparent sur les photos hero
- Vignettage subtil pour les portraits
- Format cinéma 16:9 ou 4:5 pour mobile

### 8.3 Illustrations
- Style **3D métallique** cohérent avec le logo (rendu sphérique, surfaces brossées)
- Reliefs et lumières orangées
- Pas de cartoon, pas de flat design coloré générique
- Possibilité d'**abstractions de réseaux/synapses** (lignes, nodes)

### 8.4 Iconographie produit (illustrations spot)
- Glyphes 3D simples cohérents avec l'esthétique
- Fond circulaire orange + élément argent brossé (cf. icône principale)

---

## 🎬 9. Motion design & animations

### 9.1 Principes
- **Fluidité** : easing naturel (ease-out, spring)
- **Discrétion** : animations courtes (200–400ms)
- **Sens** : chaque animation a une fonction (feedback, hiérarchie, transition)
- **Pas de gratuit** : éviter les animations décoratives qui n'apportent rien

### 9.2 Durées standard

| Type | Durée | Easing |
|---|---|---|
| Micro-interaction (hover, tap) | 150ms | ease-out |
| Transition standard | 250ms | ease-out |
| Transition d'écran | 350ms | ease-in-out |
| Animation expressive | 500–800ms | spring(damping: 0.7) |

### 9.3 Patterns d'animation
- **Hover boutons** : translateY(-1px) + shadow-glow
- **Apparition cards** : fade + slide-up de 8px
- **Match score** : compteur animé 0 → score, ease-out 800ms
- **Transitions de pages** : slide horizontal sur app mobile
- **Splash logo** : pulsation subtile + brillance qui traverse
- **Pixelisation du `p`** : effet de dispersion/réassemblage au survol

### 9.4 Lottie
- Privilégier Lottie pour les animations complexes (loaders, success states, onboarding)
- Toujours optimiser le poids (< 100 Ko par animation)
- Respect strict de la palette

---

## 🌗 10. Modes clair / sombre

### 10.1 Mode sombre (par défaut)
**C'est le mode signature de Synapplink.** Reflète l'identité premium et tech.

| Token | Valeur |
|---|---|
| `bg-base` | `#161316` |
| `bg-surface` | `#1F1A1E` |
| `bg-elevated` | `#2A2528` |
| `text-primary` | `#FFFFFF` |
| `text-secondary` | `#BABABA` |
| `text-muted` | `#6E6168` |
| `border` | `#2A2528` |
| `accent` | `#FF6D29` |

### 10.2 Mode clair (optionnel, phase 2)

| Token | Valeur |
|---|---|
| `bg-base` | `#FAFAFA` |
| `bg-surface` | `#FFFFFF` |
| `bg-elevated` | `#FFFFFF` + shadow |
| `text-primary` | `#161316` |
| `text-secondary` | `#453027` |
| `text-muted` | `#6E6168` |
| `border` | `#E5E5E5` |
| `accent` | `#FF6D29` |

### 10.3 Toggle
- Préférence système respectée par défaut
- Toggle manuel dans les paramètres
- Persistance du choix (localStorage / AsyncStorage)

---

## 📲 11. Spécifications stores (App Store / Google Play)

### 11.1 App icon
- 1024×1024 px (iOS source)
- 512×512 px (Android source)
- Fond : carré arrondi orange `#FF6D29`
- Icône : symbole argent brossé centré
- **Pas de texte** dans l'icône
- Marges de sécurité : 10% du côté

### 11.2 Boutons de téléchargement
Utiliser les **boutons officiels** :
- App Store : noir, badge officiel Apple, libellé localisé "Disponible sur l'App Store"
- Google Play : noir, badge officiel Google, libellé "Disponible sur Google Play"

### 11.3 Screenshots stores
- Format requis par Apple/Google (multiples tailles)
- 5–8 screenshots montrant les fonctionnalités phares :
  1. Hero / accueil avec matching IA
  2. Recherche de consultants
  3. Fiche consultant avec score IA
  4. Création de mission
  5. Messagerie
  6. Notation et avis
  7. Dashboard RH
- **Overlays textuels** en Neue Montreal Semibold avec accent orange
- Background dégradé `#161316 → #453027` ou photo lifestyle filtrée

---

## 🔤 12. Tone of voice (rédaction)

### Principes
- **Direct & confiant** : phrases courtes, verbes d'action
- **Humain & chaleureux** : pas de jargon froid
- **Précis** : termes professionnels exacts (consultant, mission, expertise)
- **Inclusif** : éviter le masculin systématique, préférer "vous" universel

### Mots-clés brand
✅ excellence · mouvement · connexion · expertise · matching · talent · synapse · précision · opportunité

❌ Éviter : "freelance" (trop générique), "candidat", "marketplace", "plateforme de jobs"

### Exemples
| ❌ Évite | ✅ Préfère |
|---|---|
| "Trouvez votre freelance" | "Connectez-vous au bon expert" |
| "Postez votre annonce" | "Publiez votre mission" |
| "Notre site" | "Synapplink" ou "votre espace" |
| "Algorithme" | "Matching intelligent" |

---

## 📐 13. Design tokens (extrait pour les développeurs)

### 13.1 CSS Variables / Tailwind config

```css
:root {
  /* Couleurs */
  --color-orange: #FF6D29;
  --color-orange-light: #FF8347;
  --color-orange-dark: #E55A1A;
  --color-brown: #453027;
  --color-black: #161316;
  --color-surface: #1F1A1E;
  --color-elevated: #2A2528;
  --color-silver: #BABABA;
  --color-muted: #6E6168;
  --color-white: #FFFFFF;

  --color-success: #10B981;
  --color-warning: #F59E0B;
  --color-error: #EF4444;
  --color-info: #3B82F6;

  /* Typo */
  --font-sans: 'Neue Montreal', 'Inter', system-ui, sans-serif;
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;

  /* Espacement */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-pill: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(255, 109, 41, 0.05);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 12px 32px rgba(0, 0, 0, 0.5);
  --shadow-glow: 0 0 32px rgba(255, 109, 41, 0.3);

  /* Motion */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-fast: 150ms;
  --duration-base: 250ms;
  --duration-slow: 400ms;
}
```

### 13.2 Tailwind preset (extrait)

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        synapse: {
          50:  '#FFEDE0',
          100: '#FFD4B8',
          300: '#FFB58B',
          500: '#FF6D29', // primary
          600: '#E55A1A',
          700: '#B8470F',
        },
        earth: { 500: '#453027' },
        ink: {
          900: '#0B0A0B',
          800: '#161316',
          700: '#1F1A1E',
          600: '#2A2528',
          500: '#453027',
          400: '#6E6168',
          300: '#BABABA',
        },
      },
      fontFamily: {
        sans: ['Neue Montreal', 'Inter', 'system-ui', 'sans-serif'],
      },
      borderRadius: {
        '2xl': '24px',
      },
      boxShadow: {
        glow: '0 0 32px rgba(255, 109, 41, 0.3)',
      },
    },
  },
};
```

---

## 📋 14. Checklist de conformité design

Avant tout livrable visuel, vérifier :

- [ ] Logo respecte l'espace de sécurité
- [ ] Logo non déformé, couleurs officielles
- [ ] Palette respectée (codes hex exacts)
- [ ] Typographie : Neue Montreal (ou fallback approuvé) avec les 3 weights uniquement
- [ ] Hiérarchie typographique cohérente
- [ ] Contrastes WCAG AA validés
- [ ] Espacements basés sur l'échelle 4px
- [ ] Border-radius cohérents avec les tokens
- [ ] Composants UI utilisent les tokens (pas de hard-code)
- [ ] Mode sombre soigné
- [ ] Animations fluides et discrètes
- [ ] Iconographie cohérente (style + taille)
- [ ] Photos : ambiance chaleureuse, diverse, authentique
- [ ] Tone of voice respecté dans les copies
- [ ] Responsive sur toutes les tailles d'écran
- [ ] Accessibilité : focus visible, navigation clavier, alt text

---

## 🗂️ 15. Ressources & assets

### À fournir par le design team
- [ ] Logo dans tous les formats (SVG, PNG @1x/@2x/@3x, EPS)
- [ ] App icons aux formats stores
- [ ] Favicons multi-tailles (.ico, .png, .svg)
- [ ] Police Neue Montreal (licences valides)
- [ ] Templates Figma : Design system + écrans clés
- [ ] Banque d'illustrations 3D
- [ ] Banque photo licenciée
- [ ] Lottie animations (splash, success, empty states)
- [ ] Templates email (HTML)
- [ ] Templates réseaux sociaux

### Outils recommandés
- **Design** : Figma (source de vérité)
- **Prototyping** : Figma + Principle / Rive
- **Handoff** : Figma Dev Mode
- **Versioning** : Figma branches + commit régulier
- **Documentation interactive** : Storybook (composants front)

---

## 🧭 16. Gouvernance design

### Référents
- **Direction artistique** : @aluminoux (référent identité)
- **Lead Product Designer** : à désigner
- **Design ops** : à désigner

### Processus de mise à jour
1. Toute proposition de modification de la charte passe par une revue
2. Documentation dans le changelog (`design.md` versioning)
3. Mise à jour synchronisée Figma + code (tokens)
4. Communication aux équipes (Slack design)

### Versions
- **v1.0** — Version initiale (charte fournie par @aluminoux)

---

## ©️ 17. Mentions

> Tous Droits Réservés — Synapplink
> Identité visuelle conçue par @aluminoux
> Lignes Directrices d'Identité Synapplink — Identité de Marque

---

*Cette charte est le garant de la cohérence visuelle de Synapplink. Toute exception doit être documentée et justifiée. La constance fait la force d'une marque.*
