# GUERRE IA

Jeu de décision stratégique : incarnez un dirigeant au cœur des grandes crises
de 1914 à 2003 (Juillet 1914, Munich, Berlin, Suez, Cuba, Kippour, Able Archer,
Bosnie, Irak) et d'un monde fictif (le détroit d'Orion). Cinq décisions par crise,
quatre jauges (escalade, civils, soutien intérieur, confiance adverse), un
cabinet, un canal de négociation et un bilan qui juge vos choix sur le temps long.

- 10 crises, 27 rôles jouables, 135 tours, 429 options
- 2 duels (Cuba 1962, Berlin 1948) : à deux, contre l'ordinateur ou à distance
- 3 modes : Conseiller, Chef d'État, Brouillard total
- Photos d'époque, portraits et scènes de cinéma, que l'on peut couper en bas de page
- Installable (PWA) et jouable hors connexion

## Contenu du dépôt

| fichier | rôle |
|---|---|
| `index.html` | le jeu entier : données des crises, moteur, interface, styles et photos |
| `sw.js` | service worker (mode hors connexion) |
| `manifest.webmanifest` | installation sur l'écran d'accueil |
| `icon.svg`, `icon-192.png`, `icon-512.png` | icônes |

Version du jeu : **25.0** (`<meta name="game-version">`).

## Hébergement

Le jeu est servi par GitHub Pages : **https://intimeconviction1-hue.github.io/guerre-ia/**.
Tous les chemins sont relatifs, donc il fonctionne aussi bien à la racine d'un domaine
que dans un sous-dossier. Quand `/api/ai` répond 404 (hébergement statique), le jeu
retire de lui-même les boutons de synchronisation, de salon à distance et d'IA.

## Photos

Les photos viennent de Wikimedia Commons, réduites et étalonnées (recadrage et
couleur seulement). Auteurs, licences et liens figurent dans le jeu, en bas de
page, sous « Crédits photographiques ».

## Ce qui n'est pas dans ce dépôt

Le site d'origine s'appuie sur trois routes serveur dont le code n'est pas ici :

- `/api/ai` : conseil génératif et négociation libre (la clé IA reste côté serveur) ;
- `/api/saves` : synchronisation des parties avec un compte ;
- `/api/rooms` : salons de duel à distance.

Sans elles (c'est le cas sur GitHub Pages), le jeu reste entièrement jouable : les conseillers utilisent leurs
réactions préparées, l'adversaire des duels est à règles fixes, et les parties
sont sauvegardées dans le navigateur.

## Lancer en local

```bash
npx serve .
```

Puis ouvrir l'adresse affichée. Le service worker exige `localhost` ou HTTPS.
