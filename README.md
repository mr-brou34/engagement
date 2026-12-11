# J & N — Cérémonie de Dot · 12.12.2026

Faire-part en ligne pour la cérémonie de dot de **José & Nora**, le **samedi 12 décembre 2026** à l'**Espace Marina, Lomé – Sogbossito (Togo)**.

Une seule page, sans build : tout le HTML, le CSS et le JavaScript sont dans `index.html`.

## Contenu de la page

| Section | Ancre | Contenu |
|---|---|---|
| Hero | `#top` | Monogramme, noms, date, lieu, boutons d'action |
| Invitation | `#invitation` | Texte d'invitation des familles KPOWBIE et da SILVEIRA |
| Compte à rebours | `#compte` | Jours / heures / minutes / secondes jusqu'à la cérémonie |
| Programme | `#programme` | Déroulé de la journée (08h00 → 15h00) |
| Lieu | `#lieu` | Adresse, indications d'accès, itinéraire et ajout au calendrier |
| Félicitations | `#felications` | Remerciements et vœux |

Le bouton **Itinéraire** ouvre Plans (Apple) sur iOS et Google Maps ailleurs. Le bouton **Ajouter au calendrier** génère un fichier `.ics` à la volée.

## Structure du dépôt

```
index.html          page complète (styles + scripts inclus)
hero.jpg            photo d'arrière-plan du hero
piano.mp3           musique de fond (3,9 Mo)
anim/
  coeur.json        animation Lottie du cœur
  anneaux.json      animation Lottie des anneaux
favicon*.{ico,png}  favicons et icône iOS
apple-touch-icon.png
j/                  images d'inspiration (non utilisées par la page)
_qa/                outils et captures de QA locaux — ignoré par git
```

## Technologies

- HTML / CSS / JavaScript natifs, aucune étape de compilation.
- [GSAP 3.12](https://gsap.com/) + ScrollTrigger : intro et apparitions au défilement.
- [anime.js](https://animejs.com/) : micro-animations (monogramme, boutons).
- [three.js r128](https://threejs.org/) : poussière du hero et particules en forme de cœur dans le final.
- [Lottie (bodymovin)](https://github.com/airbnb/lottie-web) : animations vectorielles.
- Polices Google : Playfair Display, Inter, Special Elite.

Toutes ces bibliothèques sont chargées depuis cdnjs / Google Fonts : la page a besoin d'une connexion réseau, mais d'aucun outil local.

Les animations respectent `prefers-reduced-motion` (Lottie et CSS désactivés, contenu affiché directement).

## Lancer en local

Les fichiers Lottie sont récupérés en `fetch`, ce qui est bloqué en `file://`. Il faut donc un petit serveur statique :

```bash
# au choix
npx serve .
python -m http.server 8000
```

Puis ouvrir <http://localhost:3000> (avec `serve`) ou <http://localhost:8000> (avec Python).

## Personnalisation

- **Date du compte à rebours** : constante `target` dans `index.html` (`new Date('2026-12-12T08:00:00+00:00')`), et date affichée dans le hero (`.date-line`). Le Togo étant en UTC+0, le décalage est direct.
- **Lieu** : texte de `.loc-addr`, destination de l'itinéraire (`btnDirections`) et bloc `LOCATION` du fichier `.ics`.
- **Programme** : blocs `.prog-item` (heure, titre, description).
- **Textes** : chaque section est en clair dans `index.html`, sans templating.

## Déploiement

Site 100 % statique : aucun build, aucune variable d'environnement, aucun serveur. Le contenu de la racine est servi tel quel.

### Vercel

1. Importer le dépôt GitHub `mr-brou34/engagement`.
2. Framework preset : **Other**. Build command : **vide**. Output directory : **`.`** (racine).
3. Déployer.

Chaque commit sur `main` redéploie automatiquement.

### Autres hébergeurs

Netlify, Cloudflare Pages, GitHub Pages ou tout serveur statique fonctionnent de la même manière : publier la racine, sans commande de build.

> `_qa/` (captures et scripts de test locaux) et `.vercel` sont exclus par `.gitignore`, ils ne sont donc jamais publiés.

## Points connus

- Les 5 bibliothèques CDN sont chargées en `<script>` synchrones dans le `<head>` : sur une première visite à froid, le loader peut durer plusieurs secondes. Les passer en `defer` (avec adaptation de l'ordre d'initialisation) réduirait ce délai.
- `piano.mp3` pèse 3,9 Mo et représente l'essentiel du poids de la page ; un encodage plus léger ou un chargement différé allégerait la première visite.
- `j/` contient des images d'inspiration qui ne sont pas utilisées par la page : elles peuvent être supprimées sans impact.
