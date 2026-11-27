# ⚖️ Matrice de décision — modèle

> **Fiche + modèle.** Une matrice de décision aide à **choisir entre plusieurs options de façon rationnelle et traçable**, en notant chaque option sur des critères pondérés. Le projet en réclame explicitement une en Phase 3 (choix d'architecture, **BC01**), mais elle sert à **tout choix important** que le Readme demande de faire « en conscience ». Voir [`TRACABILITE-COMPETENCES.md`](./TRACABILITE-COMPETENCES.md).

## À quoi ça sert

Quand plusieurs solutions sont possibles (quel type d'architecture ? quel SGBD ? étoile ou flocon ?), décider « au feeling » est risqué et indéfendable devant un jury. La matrice rend le choix **explicite** : on liste les critères qui comptent, on leur donne un poids, on note chaque option, et le total éclaire la décision.

> 🧠 La matrice n'a pas pour but de « calculer » la réponse à votre place. Elle **structure la réflexion** et **garde une trace** du raisonnement — exactement ce que le Readme exige (« les solutions doivent être choisies en conscience »).

---

## Comment ça marche

1. **Lister les options** à comparer (les colonnes).
2. **Lister les critères** de décision (les lignes) : performance, coût, scalabilité, sécurité, éco-conception, complexité…
3. **Pondérer chaque critère** (ex. de 1 = accessoire à 5 = crucial) selon son importance dans CE projet.
4. **Noter chaque option** sur chaque critère (ex. de 1 à 5).
5. **Calculer** : pour chaque case, note × poids ; puis somme par option.
6. **Lire le résultat** — et surtout, **le commenter** : le total n'est qu'un indicateur, la décision finale reste argumentée.

---

## Exemple — sur un **domaine neutre**

> Barème : poids de 1 à 5, note de 1 à 5. Score d'une case = note × poids.
> L'exemple porte sur une **association sportive** qui doit choisir où héberger son site : il montre la forme, pas votre décision.

| Critère | Poids | Option A : hébergement mutualisé | Option B : serveur dédié | Option C : cloud managé |
| --- | --- | --- | --- | --- |
| Coût annuel | 4 | 5 → 20 | 3 → 12 | 2 → 8 |
| Temps de mise en œuvre | 3 | 5 → 15 | 2 → 6 | 4 → 12 |
| Maîtrise technique | 2 | 2 → 4 | 5 → 10 | 3 → 6 |
| Réversibilité | 3 | 3 → 9 | 4 → 12 | 2 → 6 |
| **TOTAL** | | **48** | **40** | **32** |

> Lecture : l'option A l'emporte, mais la décision doit être **justifiée** : « on retient A pour son coût et sa mise en œuvre immédiate ; la réversibilité, moins bonne, est acceptée parce que le volume reste faible ».

**À vous** : quels critères retenez-vous pour votre projet, avec quels poids, et pourquoi ceux-là ? Un critère sans poids justifié est un critère décoratif.

---

## Modèle vierge à remplir

| Critère | Poids (1-5) | Option 1 | Option 2 | Option 3 |
| --- | --- | --- | --- | --- |
| _…_ | _…_ | _… → …_ | _… → …_ | _… → …_ |
| _…_ | _…_ | | | |
| **TOTAL** | | | | |

**Décision retenue :** _(quelle option, et pourquoi — au-delà du seul score)_

**Options écartées :** _(pourquoi on ne les a pas choisies — le Readme demande d'écarter « en conscience »)_

---

## Autres matrices utiles (variantes)

* **Matrice d'impact / effort** : classer des actions selon leur impact (fort/faible) et l'effort requis (fort/faible) → repérer les « quick wins ».
* **Matrice de faisabilité** : évaluer une option sur faisabilité technique, économique, organisationnelle.

> ⚠️ À l'oral, une matrice de décision est un excellent support : elle montre que vos choix sont **méthodiques et défendables**, pas arbitraires.