# Soft Body Ball Simulator — Three.js

Simulation de physique soft body en temps réel dans un environnement 3D, entièrement dans le navigateur avec **Three.js**. La balle se déforme mollement au survol du curseur et peut être attrapée et tirée à la souris.

![Three.js](https://img.shields.io/badge/Three.js-r160-black?logo=threedotjs)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange?logo=html5)
![No build tool](https://img.shields.io/badge/Build-aucun-brightgreen)

---

## Aperçu

| Mode | Action | Effet |
|------|--------|-------|
| **Hover** | Passer le curseur sur la balle | Dent molle qui rebondit |
| **Grab** | Clic maintenu sur la balle + glisser | Tirer la surface, la balle s'étire |
| **Orbite** | Clic maintenu ailleurs + glisser | Rotation de la caméra |
| **Zoom** | Scroll | Zoom avant / arrière |

---

## Prérequis

- Un navigateur moderne (Chrome, Firefox, Edge, Safari) supportant **ES Modules** et **Import Maps**
- **Aucune installation Node.js / npm** requise
- Three.js est chargé depuis un CDN (`cdn.jsdelivr.net`)
- Un **serveur HTTP local** (obligatoire — les navigateurs bloquent `fetch()` sur `file://`)

---

## Installation & lancement

### 1. Cloner le repo

```bash
git clone git@github.com:Dulery/SoftBody-Simulator-ThreeJs.git
cd SoftBody-Simulator-ThreeJs
```

### 2. Lancer un serveur local

Plusieurs options selon ce qui est installé :

```bash
# Python 3 (recommandé, présent sur la plupart des systèmes)
python3 -m http.server 8080

# Node.js
npx serve .

# PHP
php -S localhost:8080
```

### 3. Ouvrir dans le navigateur

```
http://localhost:8080
```

---

## Structure du projet

```
SoftBody-Simulator-ThreeJs/
├── index.html        # Application complète (HTML + CSS + JS)
└── Ball/
    ├── Ball OBJ.obj  # Modèle 3D principal (16 292 vertices, 29 340 faces)
    ├── Ball FBX.fbx  # Formats alternatifs
    ├── Ball DAE.dae
    ├── Ball BLEND.blend
    └── Ball 3DS.3ds
```

Tout le code tient dans `index.html` — pas de bundler, pas de dépendances locales.

---

## Comment ça marche

### Physique soft body

La simulation repose sur un système **masse-ressort** appliqué à chaque vertex du maillage :

```
accélération = (position_repos - position_actuelle) × STIFFNESS
             − vitesse × DAMPING
             + force_curseur
```

À chaque frame :
1. Un **ressort de rappel** tire chaque vertex vers sa position d'origine
2. Un **amortissement** dissipe l'énergie (évite l'oscillation infinie)
3. La **force du curseur** (hover ou grab) est appliquée aux vertices dans le rayon d'influence

Le maillage est converti en géométrie indexée avec `mergeVertices` pour que les vertices partagés entre triangles se déplacent ensemble (pas de déchirure).

### Mode Hover (déformation)

- Un **raycaster** projette un rayon depuis la caméra vers le curseur chaque frame
- Si le rayon intersecte la balle, les vertices dans un rayon `PUSH_RADIUS` autour du point de contact reçoivent une impulsion **vers le centre** de la balle
- Résultat : une dent qui se forme et rebondit

### Mode Grab (tir)

- Au `mousedown` sur la balle : un **plan de glissement** est créé, perpendiculaire à la caméra, au point d'accroche
- OrbitControls est **désactivé** pendant le grab (la caméra ne tourne pas)
- Chaque frame, le curseur est projeté sur ce plan → les vertices proches du point d'accroche (calculé sur les positions d'origine) sont attirés vers la cible avec `PULL_STIFFNESS`
- Au `mouseup` : release, OrbitControls se réactive

---

## Paramètres ajustables

Dans `index.html`, section `/* ─── Soft-body parameters ───*/` :

| Constante | Valeur par défaut | Effet |
|-----------|:-----------------:|-------|
| `STIFFNESS` | `500` | Rigidité du ressort de rappel. **Plus élevé = plus dur à déformer / rebond rapide.** |
| `DAMPING` | `11` | Amortissement. **Plus élevé = moins de rebond, s'arrête vite.** |
| `PUSH_RADIUS` | `0.48` | Rayon d'influence du curseur en mode hover (unités locales). |
| `PUSH_FORCE` | `35` | Force de la dent au survol. |
| `PULL_RADIUS` | `0.65` | Rayon de l'ancrage en mode grab. |
| `PULL_STIFFNESS` | `350` | Force d'attraction des vertices vers le curseur lors du grab. |

### Exemples de réglages

```js
// Balle très molle, très jiggly
const STIFFNESS = 60;
const DAMPING   = 4;

// Balle rigide, peu de déformation
const STIFFNESS = 800;
const DAMPING   = 20;
```

---

## Dépendances CDN

| Librairie | Version | Usage |
|-----------|---------|-------|
| [Three.js](https://threejs.org) | r160 | Rendu 3D WebGL |
| `OBJLoader` | (addon) | Chargement du modèle `.obj` |
| `OrbitControls` | (addon) | Navigation caméra |
| `BufferGeometryUtils` | (addon) | `mergeVertices` pour le maillage propre |

Toutes chargées via `https://cdn.jsdelivr.net/npm/three@0.160.0/`.

---

## Limitations connues

- La simulation est **CPU-bound** (JavaScript pur, ~16k vertices × 3 composantes par frame). Sur des machines lentes, le framerate peut baisser.
- Pas de conservation de volume : la balle peut légèrement se dégonfler si on tire très fort.
- Le modèle OBJ nécessite un serveur HTTP local (pas d'ouverture directe en `file://`).
