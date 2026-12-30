# Mini-boutique

Une petite boutique en ligne avec catalogue, panier, recherche et filtre,
réalisée avec React et TypeScript.

## Lancer le projet

```bash
npm install
npm run dev
```

## Comparaison des deux ateliers

**1. Appels à afficherPanier() et afficherCatalogue()**
Atelier 1 :je devais appeler ces fonctions moi-même, plusieurs fois,
après chaque changement. Dans l'atelier 2, je ne les écris jamais (0 fois) :
quand un état change, React met la page à jour tout seul. 

**2. Fichiers identiques**
types.ts, catalogue.ts, outils.ts et panier.ts, parce qu'ils contiennent
les données et les calculs, sans rien qui touche à l'affichage.On peut donc
les réutiliser avec ou sans React.

**3. Un avantage et une difficulté**
Avantage : react facilte le travail de maniere explicite ...
Difficulté : Tres difficile pour un debutant surtout avec les props etas et composants j'ai galere la dessus...