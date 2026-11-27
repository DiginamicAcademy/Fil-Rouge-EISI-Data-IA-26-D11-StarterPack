# 📐 Cahier des charges technique — fiche + gabarit

> **Fiche + gabarit.** Le cahier des charges technique (CDCT) dit **comment le système doit se comporter et sous quelles contraintes** : performance, sécurité, RGPD, accessibilité, éco-conception, scalabilité, exploitation. Il ne redit pas *ce que* le système doit faire — c'est le rôle du [`CAHIER-DES-CHARGES-FONCTIONNEL.md`](./CAHIER-DES-CHARGES-FONCTIONNEL.md). Exigé au bloc **BC02** (« Constituer un cahier des charges techniques respectant le RGPD et intégrant l'accessibilité PSH »). À produire en Phase 2-4 — voir [`TRACABILITE-COMPETENCES.md`](./TRACABILITE-COMPETENCES.md).

## À quoi ça sert

La [`NOTE-DE-CADRAGE.md`](./NOTE-DE-CADRAGE.md) répond à « pourquoi ce projet, pour qui, dans quelles limites ? ». Le cahier des charges technique va plus loin : il **contraint** la solution, assez précisément pour que l'équipe technique (ou un prestataire) puisse concevoir et **recetter** sans deviner. C'est le document que le jury ouvrira pour vérifier que vos choix d'architecture répondent à un besoin exprimé — pas l'inverse.

> 🧠 Une exigence mal écrite ne se teste pas. Une bonne exigence est **vérifiable** : on doit pouvoir dire, à la recette, si elle est tenue ou non (voir [`PLAN-DE-TESTS.md`](./PLAN-DE-TESTS.md)).

### ⚠️ Le piège à éviter : absorber le fonctionnel

Un CDCT qui contient les exigences fonctionnelles **fait disparaître la frontière entre le quoi et le comment** — et le jury ne peut plus vérifier ni l'un ni l'autre. Votre projet attend **deux documents distincts**. Le CDCT ne décrit donc pas les écrans, les parcours ni les règles métier : il cite les identifiants du CdCF fonctionnel (`EF-xx`) quand il en a besoin.

### Qui répond à quoi

| | Note de cadrage | CdCF **fonctionnel** | CdCF **technique** |
| --- | --- | --- | --- |
| Répond à | Pourquoi, pour qui, dans quelles limites ? | **Quoi** exactement ? | **Comment**, sous quelles contraintes ? |
| Contenu type | objectifs, périmètre, jalons, risques | acteurs, parcours, règles métier, EF-xx | ENF-xx, contraintes, architecture, recette |
| Public | commanditaire, parties prenantes | équipe, recette | équipe technique, prestataires, exploitation |
| Écrit | en premier (Phase 2) | ensuite, à partir du cadrage | en même temps que le fonctionnel, affiné en 3-4 |

---

## Les rubriques (gabarit à remplir)

### 1. Contexte et objectifs
_(Résumé bref — renvoyer vers la note de cadrage plutôt que tout réécrire.)_

### 2. Périmètre technique
* **Périmètre couvert :** _(les briques techniques concernées : base, API, interface, batchs…)_
* **Hors périmètre :** _(ce que le document ne contraint pas, et pourquoi.)_
* **Renvoi fonctionnel :** _(« le quoi est décrit dans le CdCF fonctionnel, EF-01 à EF-xx »)_

### 3. Exigences non fonctionnelles
_(Comment le système doit se comporter. Une ligne par exigence, numérotée ENF-01, ENF-02… Chaque ligne porte **son critère de vérification** : sans lui, l'exigence n'est pas opposable.)_

| Catégorie | ID | Exigence | Critère de vérification | EF servie |
| --- | --- | --- | --- | --- |
| Performance | ENF-01 | _…_ | _…_ | _EF-xx_ |
| Disponibilité | ENF-02 | _…_ | _…_ | |
| Sécurité | ENF-03 | _…_ | _…_ | |
| RGPD | ENF-04 | _(renvoyer au [`REGISTRE-RGPD.md`](./REGISTRE-RGPD.md))_ | _…_ | |
| Accessibilité (PSH) | ENF-05 | _(renvoyer à la [`NOTE-ACCESSIBILITE-PSH.md`](./NOTE-ACCESSIBILITE-PSH.md))_ | _…_ | |
| Éco-conception | ENF-06 | _(renvoyer à [`NOTE-ECO-CONCEPTION.md`](./NOTE-ECO-CONCEPTION.md))_ | _…_ | |
| Scalabilité | ENF-07 | _…_ | _…_ | |
| Exploitation | ENF-08 | _(sauvegarde, supervision, reprise — voir [`PCA-PRA-MIGRATION.md`](./PCA-PRA-MIGRATION.md))_ | _…_ | |

> La dernière colonne n'est pas décorative : elle montre qu'aucune contrainte technique n'est posée « pour le plaisir ». Une ENF qui ne sert aucune exigence fonctionnelle doit être justifiée autrement — ou retirée.

### 4. Contraintes techniques
_(SGBD imposés ou écartés et **pourquoi**, hébergement et localisation, langages, compatibilité avec l'existant des `fixtures/`, intégrations externes, licences.)_

### 5. Architecture cible
_(Schéma haut niveau ou renvoi vers le dossier d'architecture ; renvoyer vers [`MCD-MERISE.md`](./MCD-MERISE.md), [`OLTP.md`](./OLTP.md), [`OLAP.md`](./OLAP.md).)_

### 6. Données et confidentialité
_(Nature des données traitées. **Distinguez données personnelles et données sensibles** — toutes ne relèvent pas du même régime, et le jury le vérifiera. Renvoi au [`REGISTRE-RGPD.md`](./REGISTRE-RGPD.md).)_

### 7. Livrables attendus
_(Liste concrète — cohérente avec la note de cadrage et la traçabilité des compétences.)_

### 8. Planning et jalons
_(Renvoyer vers la note de cadrage plutôt que dupliquer, sauf si le CDCT a son propre planning technique.)_

### 9. Critères de recette / acceptation
_(À quoi reconnaît-on que chaque exigence est satisfaite ? Renvoyer vers [`PLAN-DE-TESTS.md`](./PLAN-DE-TESTS.md).)_

### 10. Annexes
_(Glossaire, documents de référence — [`GLOSSAIRE-METIER.md`](./GLOSSAIRE-METIER.md), schémas…)_

---

## Exemple d'extrait — sur un **domaine neutre**

> L'exemple ci-dessous porte sur une **billetterie de théâtre municipal**, volontairement sans rapport avec votre projet : il montre la **forme** attendue (niveau de précision, critère de vérification, rattachement à une EF), pas le contenu de votre livrable.

**2. Périmètre** — la brique de réservation en ligne et sa base. Hors périmètre : le site vitrine, la billetterie physique au guichet. Le fonctionnel (parcours, EF-01 à EF-12) est décrit dans le CdCF fonctionnel.

**3. Exigences non fonctionnelles (extrait)**

| Catégorie | ID | Exigence | Critère de vérification | EF servie |
| --- | --- | --- | --- | --- |
| Performance | ENF-01 | L'affichage du plan de salle tient en moins de 2 s pour une jauge de 800 places, en heure de pointe. | Mesure sur jeu de données de production, 3 passages, médiane | EF-04 |
| Sécurité | ENF-02 | Le tarif réduit n'est appliqué qu'après vérification d'un justificatif, et l'opération est tracée. | Test d'accès + revue du journal | EF-09 |
| Accessibilité | ENF-03 | Le parcours d'achat est réalisable **au clavier seul**, du choix de la place au paiement. | Parcours manuel sans souris, focus visible à chaque étape | EF-04, EF-07 |
| Éco-conception | ENF-04 | Aucune image de plus de 200 ko n'est servie sur le plan de salle. | Audit des ressources transférées | EF-04 |

**9. Critères de recette** — chaque `EF-xx` du CdCF fonctionnel correspond à au moins un cas de test ; une exigence sans test n'est pas recevable.

---

## Méthode pas à pas

1. **Partir du CdCF fonctionnel** : les `EF-xx` sont déjà là. Le CDCT ne les réécrit pas, il les contraint.
2. **Décliner les exigences non fonctionnelles** catégorie par catégorie — performance, disponibilité, sécurité, RGPD, accessibilité, éco-conception, scalabilité, exploitation. Les oublier coûte des points au BC02, explicitement.
3. **Donner à chaque ENF son critère de vérification** : un chiffre, une méthode, un seuil. « Doit être rapide » n'est pas une exigence.
4. **Rattacher chaque contrainte à ce qu'elle sert** : une EF, ou une contrainte externe (hébergement, réglementation) que vous nommez.
5. **Relire en recette** : pour chaque ENF, sauriez-vous dire « tenue » ou « non tenue » sans discuter ?

> ⚠️ **Ce que la correction regarde** : la **vérifiabilité** de chaque ENF (un seuil, une méthode), le **rattachement** aux exigences fonctionnelles, et l'absence de recopie du fonctionnel. Un CDCT dont les ENF sont des intentions — « sécurisé », « performant », « accessible » — ne démontre rien.

> 💡 **À l'oral** : on vous demandera de choisir **une** ENF et de dire comment vous la mesureriez. Préparez-en une, avec son chiffre.
