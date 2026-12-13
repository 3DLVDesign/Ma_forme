# Ma forme

Application web installable (PWA) de suivi quotidien de l'état de forme, pour un usage personnel sur smartphone Android (Chrome).

En ligne : https://3dlvdesign.github.io/Ma_forme/ (GitHub Pages, branche `main`, dossier racine). Le dépôt est **public**, condition de GitHub Pages en compte gratuit : tout fichier du dépôt, y compris celui-ci, est lisible en ligne. Aucune donnée personnelle ne doit y être commitée.

## Méthode de travail (à respecter)

- Échanges en français, en tutoyant, avec des réponses courtes.
- Le projet avance **pas à pas** : on propose, puis on attend la validation avant d'écrire du code ou de pousser quoi que ce soit.
- Si un choix reste ouvert, on pose une seule question, en donnant une recommandation.
- Chaque évolution se fait sur sa propre branche (`etape-N-description`). On la teste, on la pousse, puis on attend l'accord avant de la fusionner en avance rapide (`--ff-only`) dans `main`.
- On teste avant de proposer la fusion : Playwright est préinstallé, on utilise l'émulation `devices['Pixel 7']`, on vérifie qu'il n'y a pas d'erreurs dans la console et on envoie une capture à l'utilisateur.
- On signale honnêtement les limites techniques, par exemple ce qu'une PWA ne peut pas faire.

## Architecture

Aucun framework, aucune étape de construction, aucune dépendance.

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'appli : HTML, CSS (variables dans `:root`) et JS dans une seule balise `<script>`. |
| `manifest.webmanifest` | Nom, icônes, `display: standalone`, couleurs `#121212`. |
| `sw.js` | Service worker. Stratégie « réseau d'abord, cache si hors ligne ». **Incrémenter `CACHE` (`ma-forme-vN`) à chaque modification d'un fichier**, sinon les téléphones gardent l'ancienne version. |
| `icons/icon-192.png`, `icons/icon-512.png` | Icônes générées avec Pillow : une batterie verte sur fond `#121212`. |

### Données

- Elles sont stockées uniquement dans le `localStorage` du téléphone, sous la clé `ma-forme-entrees`.
- Format : un objet `{ "AAAA-MM-JJ": { level: 0-100, notes: string, updatedAt: ISO } }`. La date est locale et calculée par `dateKey()`.
- Export : un fichier `ma-forme-AAAA-MM-JJ.json` au format `{ app, version: 1, exportedAt, entries }`.
- Import : une **fusion**. On ajoute les jours absents. Pour un jour présent des deux côtés, la version dont `updatedAt` est la plus récente l'emporte. Une confirmation est demandée avant d'écrire.

### Fonctions en place

1. La date du jour, en toutes lettres.
2. La batterie (curseur de 0 à 100, par pas de 5). Couleurs : rouge en dessous de 30, orange de 30 à 60, vert au-dessus de 60. Voir `colorFor()`.
3. Les notes du jour et le bouton Enregistrer. La saisie du jour est rechargée à l'ouverture.
4. Un graphique en barres des 7 derniers jours glissants, avec la moyenne.
5. Un calendrier du mois à la demande (« Voir le mois »), avec des semaines commençant le lundi, une navigation ‹ › (impossible d'aller au-delà du mois en cours) et la moyenne.
6. L'export et l'import (fusion).
7. Quand on touche un jour (semaine ou calendrier), un encadré permet de lire et de **modifier** ce jour, y compris de compléter un jour oublié. Les jours futurs ne sont pas cliquables.

## Prochaine étape validée : rappel quotidien via Google Agenda

Décision : une PWA ne peut pas programmer seule une notification locale fiable. On passe donc par l'**API Google Calendar**, côté client :

- L'utilisateur choisit une heure (sur 24 h), puis touche « Programmer le rappel ». La connexion Google se fait via Google Identity Services, avec un jeton en flux client et la portée `calendar.events`.
- L'appli crée un événement récurrent quotidien (« Ma forme : ta saisie du jour »), avec une notification à 0 min et le lien vers l'appli.
- L'**identifiant de l'événement est fixé par l'appli** et mémorisé en `localStorage`. Changer l'heure **modifie** cet événement (PATCH) : jamais de doublon, rien à supprimer à la main.
- Un bouton « Supprimer le rappel » est prévu.
- Prérequis à faire avec l'utilisateur, en le guidant pas à pas : créer un projet Google Cloud, activer l'API Calendar, configurer l'écran de consentement (mode test, avec l'utilisateur comme testeur), puis créer un ID client OAuth « Application Web » avec l'origine autorisée `https://3dlvdesign.github.io`. L'ID client n'est pas un secret et peut figurer dans le code.
- Limites annoncées à l'utilisateur : un avertissement « application non validée » s'affiche, et il faut se reconnecter à chaque modification.

## Points relevés par l'analyse du 12/12/2026 (non corrigés, à proposer)

1. **Changement de jour, appli restée ouverte (important).** La date affichée, `now` (calendrier), le graphique et le formulaire sont calculés au chargement. Si l'appli reste en arrière-plan pendant la nuit, le lendemain elle affiche la date de la veille, et « Enregistrer » copie les valeurs de la veille sur la clé du jour. Correctif proposé : sur `visibilitychange` (ou `focus`), si `todayKey()` a changé, tout réinitialiser et redessiner (ou `location.reload()`).
2. **Durabilité du stockage.** Chrome peut effacer le `localStorage` si l'espace manque. Proposition : appeler `navigator.storage.persist()` au démarrage, et rappeler d'exporter si aucun export n'a été fait depuis 7 jours (mémoriser la date du dernier export).
3. **Service worker sur réseau faible.** Avec la stratégie « réseau d'abord » sans délai maximal, l'appli peut rester bloquée tant que la requête n'échoue pas. Proposition : un délai de 3 s avant de basculer sur le cache, ou la stratégie « stale-while-revalidate ».
4. **Validation à l'import.** L'expression régulière accepte des dates impossibles (ex. `2026-13-45`), et des entrées fantômes peuvent apparaître. Proposition : vérifier la date avec `keyToDate()`.
5. **Saisie non enregistrée.** Si on quitte l'appli après avoir bougé le curseur sans enregistrer, la modification est perdue sans avertissement. Proposition : un enregistrement automatique ou un indicateur « non enregistré ».
6. Mineurs : `detail.source` n'est pas utilisé. Les barres de la semaine (`role="button"`) n'ont pas d'`aria-label` explicite (date et niveau).
