# Backlog heavy-ops

## Contexte du projet

Le projet represente un outil interne avec login, dashboard, table volumineuse, analytics et parametres.

## User story 1 : Réduire le polling agressif

- Contexte: En tant que utilisateur du dashboard, je veux que les données soient actualisées uniquement lorsque cela est nécessaire afin de limiter les échanges réseau.
- Objectif: Passer de 48 requêtes par minute à moins de 10.
- Bonne pratique d eco-conception ciblee: Limiter les requêtes serveur inutiles (RGESN 6.1).
- KPI associe: Nombre de requêtes par minute.
- Repo ou ecran concerne:  OpsApp.tsx, fonction OpsApp, useEffect, setInterval(loadAll, 5000) et les 4 endpoints /api/dashboard, /api/records, /api/settings, /api/analytics.
- Critere de reussite: Moins de 10 requêtes par minute et aucune actualisation des données non consultées.
- Niveau de priorite: haute

## User story 2 : Mettre en place une pagination / lazy loading

- Contexte: En tant que utilisateur du dashboard, je veux consulter les dossiers par lots afin d'éviter le chargement massif de données.
- Objectif: Réduire le volume de données transférées.
- Bonne pratique d eco-conception ciblee: Limiter le poids des pages (RGESN 6.1).
- KPI associe: Taille de la page (Ko).
- Repo ou ecran concerne: 
  - `/table` : endpoint dossiers (180 dossiers chargés, 18 affichés)
  - `/` Journal live : flux d'événements (20 logs envoyés sur 80)
  - `/` Section "À arbitrer" : cartes dossiers avec texte long
- Critere de reussite: Chargement paginé des dossiers, Journal live : fenêtre glissante limitée aux N derniers événements (ex. 10), pas d'accumulation mémoire
   Section "À arbitrer" : texte des cartes tronqué côté serveur, détail chargé au clic  taille de la page diminuée.
- Niveau de priorite: haute

## User story 3 : simplifier les graphiques

- Contexte: En tant qu'utilisateur de la page Analyse, je veux voir uniquement
  les graphiques utiles à une décision opérationnelle, afin de ne pas rendre des
  visualisations sans valeur métier.
- Objectif: Supprimer les graphiques sans valeur métier et ne plus transmettre les 10 graphiques jamais affichés.
- Bonne pratique d eco-conception ciblee: Éviter de charger des contenus inutilisés (RGESN 6.5).
- KPI associe: le nombre de composants graphiques affichés vs le nombre justifié métier,
- Repo ou ecran concerne: Pages `/` et `/analytics`, graphiques en CSS.
- Critere de reussite: Chaque graphique affiché est justifié par un besoin
  utilisateur identifié, et aucun graphique inutilisé n'est transmis.
- Niveau de priorite: moyenne

## User story 4 : Réduire les re-renders React

- Contexte: En tant qu'utilisateur du dashboard, je veux une interface fluide
  même lors des mises à jour de données, afin d'éviter des recalculs inutiles qui
  sollicitent le CPU du poste client.
- Objectif: Réduire le nombre de re-renders identifiés dans React.
- Bonne pratique d eco-conception ciblee: Limiter les rendus inutiles côté client.
- KPI associe: Nombre de re-renders par cycle de mise à jour, mesuré avec le React Profiler.
- Repo ou ecran concerne: Page `/` composants cards, Journal live, État des files (mise à jour fréquente).
- Critere de reussite: Un composant dont les données n'ont pas changé ne se re-rend pas.
- Niveau de priorite: moyenne

## User Story 5 : Mettre en cache les données fréquemment consultées

- Contexte : En tant qu'utilisateur du dashboard, je veux que les données
  inchangées ne soient pas téléchargées à nouveau, afin de réduire les échanges réseau.
- Objectif : Aucun nouveau téléchargement des données qui n'ont pas changé.
- Bonne pratique d'éco-conception ciblée : Mettre en cache les contenus transférés (RGESN 6.2).
- KPI associé : Ko transférés par minute.
- Repo / écran concerné : `backend/src/index.ts` et `OpsApp.tsx`.
- Critère de réussite : Une donnée inchangée n'est pas téléchargée à nouveau.
- Niveau de priorité : basse

---

## User Story 6 : Réduire le poids du bundle JavaScript

- Contexte : En tant que développeur du projet, je veux analyser et réduire le
  bundle JS livré au navigateur, afin de diminuer le temps de chargement initial et
  la consommation réseau.
- Objectif : Charger le JS des pages secondaires seulement quand on les visite
  (build actuel : 182 Ko, 58 Ko en gzip).
- Bonne pratique d'éco-conception ciblée : Éviter de charger des ressources inutilisées (RGESN 6.5).
- KPI associé : Taille du JS au premier chargement (Ko).
- Repo / écran concerné : Config et bundle global.
- Critère de réussite : Le JS du premier chargement diminue et les pages
  secondaires restent fonctionnelles.
- Niveau de priorité : basse

---

## User Story 7 : Compresser les réponses de l'API

- Contexte : En tant qu'utilisateur du dashboard, je veux que les réponses de l'API
  soient compressées à la source, afin de réduire le volume transféré
  et l'empreinte carbone du service.
- Objectif : Activer la compression et passer `/api/records` de 145 Ko à moins de 20 Ko.
- Bonne pratique d'éco-conception ciblée : Compresser les ressources
  transférées, RGESN 6.3.
- KPI associé : Taille transférée de `/api/records` (Ko).
- Repo / écran concerné : `backend/src/index.ts`, middleware Express.
- Critère de réussite : En-tête `Content-Encoding` présent sur les réponses de
  l'API et taille sous les 20 Ko.
- Niveau de priorité : haute

---

## User Story 8 : Ajouter des en-têtes de cache HTTP

- Contexte : En tant qu'utilisateur revenant sur le dashboard, je veux que les
  ressources statiques déjà téléchargées ne soient pas
  re-téléchargées à chaque visite, afin de réduire la consommation réseau et
  accélérer le chargement.
- Objectif : Les ressources statiques servies par le backend sont mises en cache.
- Bonne pratique d'éco-conception ciblée : Mettre en cache les contenus transférés (RGESN 6.2).
- KPI associé : Nombre de ressources servies depuis le cache au second chargement.
- Repo / écran concerné : `backend/src/index.ts`.
- Critère de réussite : Aucun nouveau téléchargement de ces ressources au second chargement.
- Niveau de priorité : basse

## Notes

- Vous pouvez ajouter d autres user stories si necessaire.
- Le niveau de detail attendu doit permettre une priorisation exploitable.