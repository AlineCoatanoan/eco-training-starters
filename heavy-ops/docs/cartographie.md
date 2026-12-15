heavy-ops : Dashboard / outil métier / SaaS interne 

# Cartographie de cadrage

## Présentation du projet

Heavy-Ops est un tableau de bord de supervision permettant de suivre l'activité opérationnelle d'une organisation à travers différents indicateurs, des graphiques, des alertes, des rapports...

Service réel pris en exemple : Oriaa, un outil métier utilisé au quotidien par des travailleurs sociaux. Heavy-ops sert de terrain d'expérimentation.

---

## Fonctionnalités principales

Consulter un tableau de bord de supervision afin de suivre l'état
des opérations et faciliter la prise de décision.

- Consultation des indicateurs de suivi
- Visualisation de l'état des files
- Suivi des événements en temps réel
- Consultation des dossiers à arbitrer
- Visualisation de graphiques de suivi

---

## Périmètre et contraintes

Pages concernées : connexion, dashboard, table, analyse, réglages.
Pas de nouvelles fonctionnalités.

Contraintes : ne pas casser le parcours existant et garder des données assez à jour pour le suivi.

---

## Anti-patterns identifiés

### Polling agressif

Rafraîchissement fréquent des données provoquant de nombreuses requêtes réseau : 4 appels toutes les 5 secondes, sur toutes les pages. --> limiter les requêtes serveur

### Gros datasets chargés d'un coup

Chargement d'un volume important de données sans pagination : 180 dossiers chargés pour 18 affichés. --> pagination / lazy loading

### Graphiques inutiles

Affichage de visualisations peu utiles augmentant le poids de l'interface. 10 graphiques sur 16 sont transmis sans être affichés. --> interface sobre

### Re-renders fréquents

Rendus React répétés augmentant la consommation CPU, à chaque actualisation. --> optimisation des traitements React

---

## Impacts environnementaux 

Cf
https://docs.google.com/spreadsheets/d/1KsTmF1kmMaqDBw58e7PhTWOZ5g8jTZhqN1hdNIOwRq8/edit?gid=0#gid=0

---

Ajouter des expires ou cache-control headers		6 / 13 ressources cachées 
Compresser les ressources (>= 95%)		0% ressources compressées 
Minifier les css et js		8/9 css or js non minifiés 
Privilégier HTTP/2 à HTTP/1		22/22 resources utilisant HTTP/1 

EcoIndex : C (69,78). Lighthouse : 60/100 en performance, avec un LCP de 9,9 s.
Attention, ces mesures ont été faites en mode dev : elles sont à refaire sur le build.

Les résultats EcoIndex mettent en évidence plusieurs leviers d'amélioration liés au poids des ressources 
et à l'optimisation des échanges réseau. 
EcoIndex ne voit que le premier affichage, donc le polling est à mesurer à part (environ 48 requêtes/min et 113 Mo/h d'après mon calcul, à confirmer).
Ces constats serviront de base à la roadmap d'éco-conception et au backlog d'amélioration.

---

## Objectifs et indicateurs

- Moins de requêtes inutiles --> nombre de requêtes par minute
- Moins de données transférées --> Ko transférés, dossiers chargés / affichés
- Une interface plus sobre --> nombre de graphiques utiles
- Moins de travail pour le navigateur --> CPU, mémoire, temps de rendu
- Suivi global --> score EcoIndex

---

## Priorités

1. Réduire le polling
2. Paginer les dossiers
3. Compresser les réponses du serveur
4. Garder les graphiques utiles
5. Limiter les re-renders

Détail dans le backlog.md