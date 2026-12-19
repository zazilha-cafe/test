# Instrumentalisme numérique
## Charte fondatrice — V2.0

> La puissance du numérique, la simplicité de l’analogique.

### 1. Manifeste
Un écran est une feuille de papier. Une application est un instrument. Le système s’adapte à l’homme. La sophistication réside dans le fonctionnement, non dans l’apparence.

Chaque élément doit informer, permettre une action ou faciliter la compréhension. Sinon, le supprimer. Ne jamais imiter l’esthétique industrielle au détriment de la fonction.

### 2. Direction artistique
- E-ink First : noir et blanc pur, sans gris volontaire. Aucune information dépendante de la couleur.
- Manrope pour tous les textes et chiffres tabulaires, zéro non barré ; secours Arial. Titres 700, mesures 600, horloge 500, texte 400.
- Angles droits exclusivement. Aucun dégradé, ombre ou effet de relief décoratif.
- Grille de 4 px ; espacements de référence : 4, 8, 12, 16, 24, 32 px.
- Traits hiérarchisés selon leur fonction ; vérifier leur lisibilité sur le matériel réel.
- Préférer les espaces blancs aux cartes et séparateurs superflus.
- Icônes linéaires monochromes, uniquement utiles. Lucide comme base provisoire.
- Graphiques : contours, aplats, motifs, pointillés et légendes explicites.
- Sélection : inversion noir/blanc lorsque pertinente. Commande principale : rectangle noir, texte blanc. Champs : fond blanc, bordure noire.
- Hiérarchie typographique proportionnelle à l’importance et à la fréquence de consultation. Unités de même taille et graisse que les valeurs, montants insécables et colonnes numériques alignées.

### 3. Intelligence fonctionnelle
- Remplacer avant d’ajouter : une information contextuelle peut remplacer une référence devenue moins pertinente.
- Divulgation progressive : montrer les détails uniquement lorsqu’ils sont utiles.
- Saisie minimale ; calculer automatiquement les données dérivées fiables.
- Densité constante : une nouvelle fonctionnalité ne doit pas encombrer les usages existants.
- Retour immédiat, lisible, sans animation indispensable. Ne pas dépendre du survol.
- Préserver les données en cas d’erreur ; rendre les opérations destructrices explicites et réversibles lorsque possible.
- Aucun mécanisme destiné à retenir artificiellement l’attention.

### 4. Architecture technique
- Applications modulaires, utilisables indépendamment ; mutualiser les composants visuels.
- Séparer données, logique métier et présentation.
- JSON documenté, avec version de schéma explicite, identifiants stables et migrations testées.
- Conserver les faits sources ; calculer les indicateurs dérivés plutôt que les traiter comme des faits indépendants.
- Export complet, import validé avant modification, sauvegarde préalable et conservation des champs inconnus lorsque possible.
- Tester les migrations et les allers-retours export/import sur des copies de données. Ne jamais écraser silencieusement les données existantes.
- Favoriser le fonctionnement local et hors ligne ; expliciter les dépendances éventuelles.
- Prévoir navigation tactile et clavier/boutons physiques, focus visible et zones tactiles suffisantes.
- Limiter les rafraîchissements inutiles ; pas de secondes sur l’horloge, pas d’animations continues. La compatibilité E-ink réelle dépend du matériel et doit être testée.

### 5. Écosystème et décisions ouvertes
L’accueil est une horloge et une porte d’entrée vers les outils. L’heure domine, la date reste secondaire. Aucun numéro de module, logo ou métadonnée sans utilité. La disposition définitive et les modules restent ouverts.

Patrimoine et Musculation sont les premiers terrains d’expérimentation. Ne pas modifier leurs schémas existants sans les examiner et prévoir une migration compatible.

### 6. Contrôle avant livraison
- Chaque élément visible a-t-il une fonction ?
- L’interface reste-t-elle compréhensible sans couleur ?
- Les commandes, champs, erreurs et réglages respectent-ils la même DA ?
- La nouvelle fonctionnalité simplifie-t-elle l’usage existant ?
- Les données sont-elles exportables et récupérables après une refonte ?
- Les interactions sont-elles utilisables sans animation ni survol ?
- Les décisions non validées et les limites matérielles sont-elles explicites ?

### 7. Évolution
Cette charte est versionnée. Distinguer les principes permanents des paramètres expérimentaux. Toute modification doit répondre à un besoin réel observé, puis être évaluée sur les applications existantes.

### 8. Normes V2.0
- Compact ne veut pas dire petit : valoriser les données, compacter les commandes.
- Calendrier personnalisé, sélecteurs rectangulaires, champs sans style natif parasite ; focus visible et clavier utilisable.
- Graphiques : zone de tracé centrée et maximale, graduations à droite à l’intérieur si lisibles, axe horizontal unique interactif, hauteur mobile cible 240–280 px, légende intégrée, lignes sans lissage, dates exactes et données manquantes non inventées. Histogrammes accolés ou centrés.
- Navigation principale soulignée, sélection principale inversée, sélection secondaire soulignée.
- Options contextuelles, allocations préremplies, confirmations inline.
- Vérifier les marges, colonnes fixes, débordements, calculs, imports/exports, interactions et rendu mobile avant livraison.
- La bibliothèque initiale ne constitue pas encore un moteur financier ni un moteur graphique complet.

### 9. Finitions V2.1
- Allocation : noir plein, hachures, blanc bordé ; points réservés aux distinctions supplémentaires.
- Courbes : échantillon du trait dans un rectangle noir si actif, blanc sinon ; montants toujours visibles.
- Valeur et unité de même taille et graisse, bloc insécable ; décimales seulement si utiles.
- États vides sobres, sans données fictives ; action pertinente si disponible.
- Compacter les lignes de données sans sacrifier les cibles tactiles.
