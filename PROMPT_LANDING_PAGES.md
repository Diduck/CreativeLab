# PROMPT — 3 Prototypes Landing Page · Festival d'Annecy 2026

> Copie-colle ce prompt dans une nouvelle conversation Claude Code.
> Attache l'image IDENTITE.png au message.

---

## LE PROMPT :

```
/frontend-design

Regarde l'image IDENTITE.png jointe — c'est la direction artistique du Festival International du Film d'Animation d'Annecy 2026. Analyse-la en détail (couleurs, typo, formes géométriques, grain, tags/pills, espacement).

Crée **3 prototypes HTML/CSS différents** de landing page pour ce festival. Chaque prototype = **1 fichier HTML autonome** (CSS inline ou <style>, pas de framework, Google Fonts OK). Nomme-les `prototype-1.html`, `prototype-2.html`, `prototype-3.html`.

---

## DIRECTION ARTISTIQUE STRICTE (extraite de l'identité)

### Palette — AUCUNE EXCEPTION
| Rôle | Hex | Usage |
|---|---|---|
| Electric Violet | `#AD68FF` | Accent, masterclass tags, highlights |
| Vivid Blue | `#008CFF` | Accent secondaire, horaires, liens |
| Acid Lime | `#D5FB00` | Tags jours, headers sections, énergie |
| Black | `#000000` | Texte principal, règles, typo lourde |
| White | `#FFFFFF` | Background dominant, respiration |

**Règles couleur :**
- Flat uniquement — PAS de gradients entre couleurs
- PAS de gris, pas d'off-white, pas de tints, pas de rgba dilué
- La couleur = accent, pas remplissage — sauf 1 bloc hero bold par page
- Background dominant = blanc ou noir

### Typographie
- **Headlines** : Ultra-bold condensed grotesque, ALL-CAPS → utilise `font-family: 'Anton', 'Oswald', sans-serif` (Google Fonts)
- **Body** : Clean geometric sans → `font-family: 'Inter', 'Space Grotesk', sans-serif`
- **Horaires** : Monospace → `font-family: 'Space Mono', 'JetBrains Mono', monospace`
- **Tags/Labels** : Uppercase, letter-spacing: 0.15em, très petit
- **3 tailles max** : Grande (headline), Moyenne (titres events), Petite (metadata)
- JAMAIS de serif, script, décoratif

### Header visuel
- Formes géométriques abstraites (triangles, diagonales, fragments) dans les couleurs de la palette
- Texture grain/bruit visible (CSS noise ou SVG filter) — style risograph/sérigraphie
- Transition fade-to-white vers le bas (le grain s'évapore)
- Composition asymétrique — JAMAIS centré

### Layout
- **AÉRÉ** — le white space est un élément de design
- Chaque bloc texte = au minimum sa propre hauteur en marge au-dessus et en-dessous
- Séparateurs = lignes fines horizontales (0.5px, noires), PAS de boxes
- Asymétrie requise — pas tout centré

### Tags/Pills
```css
/* Style des pills */
.tag {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 100px;
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  font-weight: 700;
}
/* Masterclass, Cérémonie, Exclusivité → fond #AD68FF texte blanc */
/* Panel, Industrie → fond #008CFF texte blanc */
/* Grand Public, Plein Air → fond #D5FB00 texte noir */
/* Exposition, MIFA Campus → border only, pas de fill */
```

---

## LES 3 PROTOTYPES — Structures DIFFÉRENTES

### Prototype 1 — "EDITORIAL SCROLL"
Structure longue, scroll vertical immersif :
- Hero plein écran avec illustration géométrique + titre massif
- Sections empilées verticalement avec beaucoup d'air
- Navigation sticky minimaliste (juste le nom du festival + un CTA)
- Le programme défile jour par jour, séparé par de grandes bandes `#D5FB00`
- Section Cristal d'Honneur avec un grand bloc noir plein écran
- Effet parallax léger sur le header (CSS only)
- Footer avec infos pratiques en grille asymétrique
- **Pas de sidebar, pas de colonnes — une seule colonne large**

### Prototype 2 — "DASHBOARD FESTIVAL"
Structure modulaire en grille :
- Header compact avec titre + dates
- **Grille Bento-style** : des cartes de tailles variées (grandes, moyennes, petites)
- Une grande carte hero pour le Cristal d'Honneur Mike Judge
- Des cartes collapsibles (détails/summary HTML natif) pour chaque jour du programme — clic pour déplier
- Section "En ce moment" avec mise en avant dynamique (CSS animation pulse sur le tag)
- Cartes avec bordure gauche colorée (violet pour masterclass, bleu pour compétition, lime pour grand public)
- Sidebar fixe à gauche avec les jours comme navigation d'ancrage
- **Feeling : app/dashboard, pas site classique**

### Prototype 3 — "MAGAZINE SPREADS"
Structure en sections plein écran façon magazine :
- Chaque "spread" = 100vh, snap scroll (CSS scroll-snap)
- Spread 1 : Cover — illustration + titre + dates (plein écran)
- Spread 2 : Cristal d'Honneur — layout asymétrique, grand texte à gauche, metadata à droite
- Spread 3 : Programme Lundi-Mardi en layout 2 colonnes décalées
- Spread 4 : Programme Mercredi-Jeudi
- Spread 5 : Programme Vendredi-Samedi-Dimanche
- Spread 6 : Infos pratiques + sponsors
- Navigation dots sur le côté droit (comme un slider vertical)
- Chaque spread a un élément graphique fort (bande de couleur diagonale, forme géométrique)
- **Feeling : portfolio/lookbook d'agence de design**

---

## CONTENU DU FESTIVAL (identique pour les 3 prototypes)

### Infos générales
- Festival International du Film d'Animation d'Annecy
- 64e édition
- 21 — 27 juin 2026
- Lieux : Bonlieu · Impérial Palace · Le Pâquier
- Site : annecyfestival.com
- Hashtags : #AnnecyFestival #MIFA2026
- Slogan : "L'animation prend la ville."

### Cristal d'Honneur
- MIKE JUDGE
- Créateur de King of the Hill & Beavis and Butt-Head

### Programme jour par jour

**DIMANCHE 21 JUIN — OUVERTURE**
- 10:00 — Accueil & Accréditations · Hall Bonlieu
- 14:00 — Séance d'Ouverture · Bonlieu Grande Salle — Courts Métrages sélection
- 18:00 — Masterclass Michel Gondry · "De l'image au mouvement : 30 ans de désordre créatif" [MASTERCLASS]
- 20:30 — Cocktail d'Ouverture · Terrasse du Pâquier
- 22:00 — Midnight Shorts [HORS COMPÉTITION]

**LUNDI 22 JUIN — COURTS MÉTRAGES / MIFA**
- 09:30 — MIFA Conférence d'ouverture · Impérial Palace
- 11:00 — Compétition Courts Métrages Programme A · Bonlieu
- 14:00 — Masterclass Joanna Quinn · "Le corps animé" [MASTERCLASS]
- 16:00 — Compétition Courts Métrages Programme B
- 18:00 — MIFA Campus Student Pitch · GOBELINS · La Poudrière · MOME · Rubika [MIFA CAMPUS]
- 20:00 — Projection Plein Air · "Arco" — Ugo Bienvenu [PLEIN AIR]

**MARDI 23 JUIN — LONGS MÉTRAGES / EXHIBITIONS**
- 10:00 — Compétition Longs Métrages Programme A
- 11:30 — Panel Animation & IA · "Outils du futur ou fin de l'artisan ?" [PANEL]
- 14:00 — Compétition Longs Métrages Programme B
- 15:30 — Séance de Dédicaces · Hall Bonlieu [GRAND PUBLIC]
- 17:00 — Exposition "Arcane : The Exhibition" · Fortiche × Riot Games [EXPOSITION]
- 20:30 — Midnight Shorts Sélection Off-Limits [OFF-LIMITS]

**MERCREDI 24 JUIN — SÉRIES / VR / RÉCOMPENSES**
- 10:00 — Compétition Séries Programme A · Bonlieu Petite Salle
- 11:00 — Tech Workshops MIFA · SideFX · TVPaint · Procreate · Blender [MIFA CAMPUS]
- 14:00 — Compétition VR & Œuvres Immersives
- 16:00 — Panel Femmes dans l'Animation · 10 ans Women in Animation [PANEL]
- 18:00 — Cérémonie Cristal Honorifique · MIKE JUDGE [CÉRÉMONIE]
- 22:00 — Soirée Officielle · Impérial Palace

**JEUDI 25 JUIN — FILMS DE FIN D'ÉTUDES**
- 10:00 — Compétition Films de Fin d'Études Programme A
- 12:00 — Déjeuner MIFA Studios Recruteurs · Disney · Illumination · LAIKA · Netflix [INDUSTRIE]
- 14:00 — Compétition Films de Fin d'Études Programme B
- 17:00 — Masterclass Matt Groening · "Les Simpson, 35 ans après" [MASTERCLASS]
- 20:00 — Projection Plein Air Programme Famille [GRAND PUBLIC]

**VENDREDI 26 JUIN — CONTRECHAMP / CLÔTURE**
- 10:00 — Compétition Contrechamp Longs Métrages
- 11:30 — Panel Studio Warner Bros. Animation
- 14:00 — Compétition Contrechamp Courts Métrages
- 16:30 — Avant-Première "Elio" — Pixar [EXCLUSIVITÉ]
- 20:00 — Cérémonie de Clôture & Palmarès · Bonlieu Grande Salle [CÉRÉMONIE]
- 22:30 — Midnight Specials Nuit de Clôture

**SAMEDI 27 JUIN — GRAND PUBLIC · ENTRÉE LIBRE**
- 10:00→22:00 — Journée Grand Public · Animations · Cosplay · Ateliers · Dédicaces [GRAND PUBLIC]
- 14:00 — Rétrospective "60 ans de cristaux"

### Sponsors (texte simple, pas de logos)
- Partenaires Officiels : CNC · Ville d'Annecy · Région Auvergne-Rhône-Alpes
- Partenaires Industrie : Netflix · Riot Games · Ubisoft · Blender Foundation · Autodesk · Epic Games
- Partenaires Pédagogiques : GOBELINS · La Poudrière · Rubika · MOME Budapest
- Médias : Animation Magazine · Variety · ARTE

### Infos pratiques
- Accès : Gare d'Annecy à 5 min à pied
- Navettes gratuites : Bonlieu ↔ Impérial Palace
- Accréditations : Pro · Presse · Étudiant · Grand Public

---

## RÈGLES DE QUALITÉ

1. **Responsive** — chaque prototype doit être lisible sur mobile (media queries)
2. **Animations CSS subtiles** — fade-in au scroll (IntersectionObserver JS minimal), hover sur les tags, transitions douces
3. **Texture grain** — utilise un pseudo-element ::after avec un SVG noise filter ou une image de bruit en overlay sur le header
4. **Pas de JS framework** — vanilla JS uniquement si nécessaire (collapsibles, scroll-snap, intersection observer)
5. **Chaque fichier est 100% autonome** — ouvrable directement dans un navigateur
6. **Code propre** — HTML sémantique, classes BEM ou descriptives, commentaires de section

## CE QU'IL NE FAUT PAS FAIRE
- Utiliser des couleurs hors palette
- Centrer tous les éléments
- Faire un design générique "template bootstrap"
- Utiliser des images placeholder (unsplash, lorem picsum) — les visuels sont géométriques/abstraits en CSS/SVG
- Ajouter des icônes Font Awesome ou emoji
- Faire un layout cramé sans air

## IMAGES À GÉNÉRER

Si tu as besoin d'images spécifiques (header illustration, textures), dis-le moi avec le prompt exact pour les générer dans le bon style (risograph, grain, formes géométriques abstraites dans la palette #AD68FF #008CFF #D5FB00 #000000) et je te les fournirai.

Commence par le Prototype 1, puis enchaîne avec le 2 et le 3.
```
