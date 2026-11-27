# 💶 Règles de calcul de la rémunération du chasseur

> **Fiche + modèle.** Le Readme décrit la rémunération du chasseur en trois phrases : honoraires = fixe + pourcentage, barème par tranches variable dans le temps et par chasseur, performance calculée sur cinq critères. Trois phrases ne suffisent pas à écrire une ligne de code ni à modéliser une table. Ce document transforme ces phrases en **algorithme exécutable**, en distinguant systématiquement ce qui est **règle métier** (imposé par le Readme) de ce qui est **paramètre** (valeur qu'il faut trancher).
>
> Spécification exécutable associée : [`user-stories/10_calcul_remuneration_chasseur.feature`](../user-stories/10_calcul_remuneration_chasseur.feature).
> Vocabulaire : [`GLOSSAIRE-METIER.md`](./GLOSSAIRE-METIER.md) · Phase 2 · **BC02 / BC05**

## Sommaire

1. [Pourquoi ce document](#1-pourquoi-ce-document)
2. [Règle métier vs paramètre](#2-règle-métier-vs-paramètre)
3. [Vue d'ensemble du calcul](#3-vue-densemble-du-calcul)
4. [Étape 0 — Le droit à rémunération](#4-étape-0--le-droit-à-rémunération)
5. [Étape 1 — L'assiette : les honoraires](#5-étape-1--lassiette--les-honoraires)
6. [Étape 2 — Le score de performance](#6-étape-2--le-score-de-performance)
7. [Étape 3 — Le taux de tranche](#7-étape-3--le-taux-de-tranche)
8. [Étape 4 — Ancienneté et performance](#8-étape-4--ancienneté-et-performance)
9. [Étape 5 — Le montant et son arrondi](#9-étape-5--le-montant-et-son-arrondi)
10. [Exemple chiffré complet](#10-exemple-chiffré-complet)
11. [Conséquences sur le modèle de données](#11-conséquences-sur-le-modèle-de-données)
12. [Anomalies constatées sur l'existant](#12-anomalies-constatées-sur-lexistant)
13. [Décisions à trancher](#13-décisions-à-trancher)

---

## 1. Pourquoi ce document

Le constat de l'entreprise — « l'organisation actuelle de la base de données ne permet pas de gérer totalement nos besoins métiers » — se vérifie de façon spectaculaire sur la rémunération. La base existante porte la règle dans **une seule colonne** : `utilisateurs.taux_commission DECIMAL(4,2)`. Une colonne ne peut pas exprimer une grille qui varie simultanément **dans le temps**, **par tranche de montant** et **par chasseur**. Tant que la règle n'est pas écrite noir sur blanc, on ne peut ni prouver que le modèle actuel est insuffisant, ni dimensionner le modèle cible.

Ce document sert donc trois usages :

* **Phase 1 (audit)** — étayer le registre d'anomalies avec une démonstration chiffrée, et non une impression.
* **Phase 2 (modèle cible)** — dériver les tables `baremes_commission` et `paiements` de la règle plutôt que l'inverse.
* **Phase 4 (tests)** — alimenter le plan de tests unitaires ; chaque `Règle:` du fichier `.feature` associé devient une suite de cas.

---

## 2. Règle métier vs paramètre

C'est la distinction la plus importante du document. Confondre les deux, c'est présenter en soutenance des chiffres inventés comme des exigences client.

|                 | **Règle métier**                                      | **Paramètre**                                   |
|-----------------|-------------------------------------------------------|-------------------------------------------------|
| Origine         | Le Readme, le glossaire, le client                    | Une décision de conception                      |
| Exemple         | « les honoraires = un montant fixe + un pourcentage » | « le fixe vaut 3 000 € »                        |
| Si on la change | Le métier n'est plus respecté                         | Le calcul reste juste, le résultat change       |
| Où ça vit       | Dans le **code** et le **schéma**                     | Dans une **table de paramètres**, jamais en dur |

**Ce que le Readme impose (non négociable) :**

1. Les honoraires = **montant fixe + pourcentage du prix d'achat**, collectés par le notaire, en sus du prix.
2. La part du chasseur est une **fraction de ces honoraires**, pas du prix du bien.
3. Le barème est **par tranches de montant**, **variable dans le temps**, et **différent par chasseur**.
4. Le taux dépend de l'**ancienneté** et de la **performance** du chasseur.
5. La performance se calcule sur **exactement cinq critères** : délai mandat → acte *arrondi à la semaine inférieure*, exclusivité du mandat, nombre de ventes réussies, nombre de mandats signés, nombre de visites avant achat — **« moins il y en a, plus la rémunération monte »**.
6. Mandat **exclusif** : le chasseur est payé même si le client trouve seul. **Non-exclusif** : il peut ne pas l'être.
7. Le mandat vaut **6 mois**, renouvelable.

**Ce que ce document propose (à valider avec le client) :** toutes les valeurs numériques — le fixe, le pourcentage, les bornes de tranches, les taux, la notation des cinq critères, leurs poids, l'effet de l'ancienneté, l'amplitude de la modulation et les bornes du taux final. Elles sont signalées par la mention *(paramètre)*.

---

## 3. Vue d'ensemble du calcul

```
                acte authentique signé
                          │
         ┌────────────────▼────────────────┐
   0.    │ Droit à rémunération ?          │──── non ──► R = 0
         │ (exclusivité × origine × durée) │
         └────────────────┬────────────────┘
                         oui
                          │
   1.    H  = F + t × P                      assiette (honoraires entreprise)
   2.    S  = Σ poids × note(critère)        score de performance ∈ [0 ; 100]
   3.    r₀ = barème(chasseur, date, P)      taux de la tranche
   4.    r  = borne(r₀ × (1 + a + p))        a = ancienneté, p = performance
   5.    R  = arrondi(r × H)                 rémunération du chasseur
                          │
                          ▼
              valeurs figées dans `paiements`
```

L'ordre n'est pas indifférent : le score `S` est calculé **avant** le taux parce qu'il le module, et tout est calculé **à la date de l'acte** parce que le barème bouge.

---

## 4. Étape 0 — Le droit à rémunération

Aucun montant n'est calculé tant que le droit n'est pas établi. Le Readme croise deux dimensions : l'exclusivité du mandat et l'origine de la vente.

| Origine de la vente            | Mandat **exclusif** | Mandat **non-exclusif** |
|--------------------------------|---------------------|-------------------------|
| Le chasseur a présenté le bien | Rémunéré            | Rémunéré                |
| Le client a trouvé seul        | **Rémunéré**        | **Non rémunéré**        |
| Un chasseur d'une autre agence | *cas impossible*    | Non rémunéré            |

À quoi s'ajoute la condition de validité : `date_fin = date_signature + 6 mois`. Un acte signé après cette date n'ouvre aucun droit, sauf renouvellement du mandat.

> ⚠️ Le Readme écrit « le chasseur **pourra** ne pas être rémunéré » pour le mandat non-exclusif. Ce conditionnel est une **ambiguïté à lever avec le client** : est-ce une absence totale de rémunération, ou une indemnité forfaitaire couvrant le travail effectué ? Nous retenons R = 0 *(paramètre)*, mais le modèle doit prévoir le cas — d'où l'intérêt de stocker le **motif** du droit refusé dans `paiements`.

**Unicité du bénéficiaire** — en non-exclusif, plusieurs chasseurs peuvent travailler pour le même client, mais la vente ne rémunère que « le chasseur à l'origine de la transaction aboutie ». Il n'y a donc **jamais de partage** : la part chasseur va à un seul chasseur, à 100 %.

---

## 5. Étape 1 — L'assiette : les honoraires

$$H = F + t \times P$$

| Symbole | Signification                         | Nature        | Valeur retenue |
|---------|---------------------------------------|---------------|----------------|
| `P`     | Prix d'achat acté                     | donnée        | —              |
| `F`     | Part fixe des honoraires              | *(paramètre)* | **3 000,00 €** |
| `t`     | Part proportionnelle                  | *(paramètre)* | **2,5 %**      |
| `H`     | Honoraires encaissés par l'entreprise | résultat      | —              |

| Prix d'achat `P` | Honoraires `H` | `H` en % du prix |
|-----------------:|---------------:|-----------------:|
|        180 000 € |     7 500,00 € |           4,17 % |
|        250 000 € |     9 250,00 € |           3,70 % |
|        420 000 € |    13 500,00 € |           3,21 % |
|        620 000 € |    18 500,00 € |           2,98 % |
|        800 000 € |    23 000,00 € |           2,88 % |

La part fixe rend les honoraires **dégressifs en pourcentage** : elle protège la rentabilité des petits dossiers, dont le coût de traitement est le même que celui des gros. C'est précisément la raison d'être d'un « fixe + pourcentage » plutôt que d'un pourcentage seul.

**Trois points de vigilance :**

* `F` et `t` sont **versionnés dans le temps**, au même titre que le barème. On applique ceux en vigueur à la date de l'acte.
* Les honoraires sont payés **par l'acquéreur**, **séparément** du prix du bien, et **collectés par le notaire** pour le compte de l'entreprise. Le notaire est le tiers de confiance qui sécurise l'encaissement — il n'intervient pas dans le calcul.
* `H` est un montant **HT**. La TVA et la facturation du chasseur relèvent du cycle de paiement, pas du calcul de la part.

---

## 6. Étape 2 — Le score de performance

Les cinq critères sont **imposés** ; leur notation et leur pondération sont *(paramètres)*. Chaque critère est ramené sur une échelle 0–100 pour que les poids soient comparables entre eux.

Deux critères portent sur **la vente en cours** (transactionnels), trois sur **l'activité du chasseur** — comptés sur **douze mois glissants** précédant la date de l'acte *(paramètre : la fenêtre)*.

| #  | Critère (imposé)                                                      | Portée  | Notation *(paramètre)*                                                         | Poids |
|----|-----------------------------------------------------------------------|---------|--------------------------------------------------------------------------------|------:|
| S₁ | Délai signature du mandat → acte, **arrondi à la semaine inférieure** | vente   | ≤ 12 sem. : 100 · 13-20 : 80 · 21-28 : 60 · 29-36 : 40 · 37-48 : 20 · > 48 : 0 |  25 % |
| S₂ | Mandat exclusif ou non                                                | vente   | exclusif : 100 · non-exclusif : 60                                             |  10 % |
| S₃ | Nombre de ventes réussies                                             | 12 mois | `min(100 ; ventes × 20)`                                                       |  25 % |
| S₄ | Nombre de mandats signés                                              | 12 mois | `min(100 ; mandats × 10)`                                                      |  15 % |
| S₅ | Nombre de visites avant achat                                         | vente   | ≤ 3 : 100 · 4-6 : 80 · 7-9 : 60 · 10-12 : 40 · 13-15 : 20 · > 15 : 0           |  25 % |

$$\text{semaines} = \left\lfloor \frac{\text{date acte} - \text{date signature mandat}}{7} \right\rfloor$$

$$S = 0{,}25\,S_1 + 0{,}10\,S_2 + 0{,}25\,S_3 + 0{,}15\,S_4 + 0{,}25\,S_5$$

**Le sens de variation de S₁ et S₅ est inversé, et c'est voulu.** Le Readme est explicite : « au moins il y en a, au plus la rémunération monte ». Un chasseur qui trouve le bon bien en quatre visites et trois mois a mieux travaillé — pour le client comme pour l'entreprise — que celui qui en a fait visiter vingt en cinq mois. La performance récompense la **justesse du ciblage**, pas le volume d'activité.

**Pourquoi la fenêtre glissante ?** Sans elle, S₃ et S₄ ne feraient que croître avec l'ancienneté : un chasseur ne pourrait jamais voir son score baisser, et l'ancienneté serait comptée deux fois. Les douze mois glissants mesurent l'activité **récente**, l'ancienneté mesure l'expérience — deux choses distinctes.

**Trois interactions à connaître :**

* S₂ **avantage structurellement l'exclusivité** (100 contre 60), ce qui pousse le chasseur à faire signer des mandats exclusifs. C'est un choix d'entreprise assumé — l'exclusivité sécurise sa rémunération. À valider comme tel.
* S₃ et S₄ sont corrélés : un chasseur qui signe beaucoup de mandats vend plus. Une variante consiste à remplacer S₄ par le **taux de transformation** `ventes / mandats`, qui mesure l'efficacité plutôt que le volume. Nous conservons les deux critères séparés pour rester littéralement fidèle au Readme, mais la variante mérite d'être posée au client.
* S₁ et S₅ se dégradent tous deux quand la recherche s'éternise. Ils pèsent ensemble 50 % du score : le modèle est délibérément sévère sur les dossiers qui traînent.

---

## 7. Étape 3 — Le taux de tranche

Le barème est une grille **par tranches de montant**, **datée**, et **rattachée à un chasseur** — les trois dimensions du Readme.

> 🔑 **Le taux s'applique aux honoraires `H`, jamais au prix `P`.** Le Readme définit le barème comme « sa part de ce que paye le client à l'entreprise ». Se tromper d'assiette multiplie le résultat par trente.

| Tranche sur `P`     | `r₀` *(paramètre)* |
|---------------------|-------------------:|
| < 200 000 €         |               30 % |
| 200 000 – 349 999 € |               35 % |
| 350 000 – 499 999 € |               40 % |
| 500 000 – 749 999 € |               45 % |
| ≥ 750 000 €         |               50 % |

**Barème par palier, pas par tranches marginales.** Le scénario `@bareme` dit : « la part reversée correspond à **la** tranche du barème applicable à ce montant ». Un seul taux s'applique donc à la totalité des honoraires, sans découpage à la manière de l'impôt sur le revenu. C'est plus simple à expliquer à un chasseur — et c'est la lecture littérale de la règle.

> ⚠️ **Effet de seuil.** Le barème par palier crée une discontinuité aux bornes : à 349 999 € le taux est de 35 %, à 350 000 € il passe à 40 %. Sur les honoraires correspondants, cela représente un saut d'environ 600 € de rémunération pour 1 € de prix supplémentaire. C'est acceptable ici — le chasseur ne choisit pas le prix du bien, qui se négocie avec le vendeur — mais il faut l'avoir identifié. Un barème progressif le supprimerait, au prix d'un calcul moins lisible.

**Sélection de la ligne applicable :**

```sql
WHERE (chasseur_id = :chasseur OR chasseur_id IS NULL)   -- barème propre, sinon défaut
  AND :date_acte BETWEEN date_debut AND COALESCE(date_fin, '9999-12-31')
  AND :prix      BETWEEN montant_min AND COALESCE(montant_max, 999999999)
ORDER BY chasseur_id DESC   -- le barème nominatif prime sur le barème par défaut
LIMIT 1
```

Deux principes en découlent : un **barème par défaut** couvre tous les chasseurs (`chasseur_id IS NULL`), et un **barème nominatif** le surcharge quand il existe. C'est ce qui permet de négocier une grille avec un chasseur senior sans dupliquer la grille entière pour tout le monde.

---

## 8. Étape 4 — Ancienneté et performance

$$a = \min(2\% \times \text{années révolues} \;;\; 10\%) \qquad \textit{(paramètre)}$$

$$p = \frac{S - 50}{50} \times 20\% \qquad \textit{(paramètre)}$$

$$r = \text{borne}\big(r_0 \times (1 + a + p)\;;\; 20\%\;;\; 60\%\big)$$

| Composante      | Amplitude                     | Rôle                                                           |
|-----------------|-------------------------------|----------------------------------------------------------------|
| `a` ancienneté  | 0 % → +10 % (plafond à 5 ans) | Fidélise, reconnaît l'expérience acquise                       |
| `p` performance | −20 % → +20 %, pivot à S = 50 | Récompense le travail de **cette** vente et l'activité récente |
| bornes          | 20 % ≤ `r` ≤ 60 %             | Garantit une marge à l'entreprise et un plancher au chasseur   |

Ce sont des variations **relatives** : `+6 %` appliqué à un taux de base de 40 % donne 42,4 %, pas 46 %. Les deux effets s'additionnent avant d'être appliqués, ce qui évite qu'un chasseur ancien **et** performant voie ses bonus se composer de façon explosive.

**Le pivot à 50 est le point d'équilibre** : un chasseur exactement moyen touche le taux de sa tranche, ni plus ni moins. Au-dessus il gagne davantage, en dessous il est pénalisé. Le barème reste ainsi lisible : « 40 %, plus ou moins selon toi ».

> 📐 **Sur les bornes.** Avec la grille proposée, le plafond à 60 % **mord** : un chasseur de 5 ans d'ancienneté, au score maximal, sur un bien à 800 000 €, atteindrait 50 % × 1,30 = 65 % et se voit ramené à 60 %. Le plancher à 20 %, lui, **ne mord jamais** : le pire cas possible est 30 % × 0,80 = 24 %. C'est un garde-fou pour l'avenir, pas une contrainte active aujourd'hui — à conserver, car il protège le chasseur si la grille est un jour revue à la baisse.

---

## 9. Étape 5 — Le montant et son arrondi

$$R = \text{arrondi}_{2}\big(r \times H\big)$$

La chaîne d'arrondi doit être fixée explicitement, sinon deux implémentations donneront deux résultats à quelques centimes près — et un chasseur qui recompte trouvera l'écart.

| Grandeur         | Précision                          | Mode           |
|------------------|------------------------------------|----------------|
| Score `S`        | 1 décimale                         | demi supérieur |
| Taux final `r`   | 4 décimales (soit 0,01 point de %) | demi supérieur |
| Rémunération `R` | 2 décimales (centime)              | demi supérieur |

**Aucun arrondi intermédiaire** en dehors de ces trois : on calcule en pleine précision et on arrondit au moment de stocker. La marge de l'entreprise se déduit par différence — `H − R` — et n'est jamais arrondie séparément, sous peine de voir apparaître un centime fantôme.

---

## 10. Exemple chiffré complet

**Situation.** Bruno, 3 ans d'ancienneté, 4 ventes et 9 mandats sur douze mois. Mandat **exclusif** signé le 14/11/2025 puis **renouvelé** le 14/05/2026 — il court donc jusqu'au 14/11/2026 et reste valide à la date de l'acte —, acte authentique le 30/07/2026, **5 visites** avant achat, bien acquis **420 000 €**.

| Étape               | Détail du calcul                                   |        Résultat |
|---------------------|----------------------------------------------------|----------------:|
| **0. Droit**        | mandat exclusif, valide, vente issue du dispositif |          ouvert |
| **1. Honoraires**   | `3 000 + 2,5 % × 420 000`                          | **13 500,00 €** |
| S₁ délai            | `⌊258 j / 7⌋` = 36 sem. → tranche 29-36            |              40 |
| S₂ exclusivité      | exclusif                                           |             100 |
| S₃ ventes           | `min(100 ; 4 × 20)`                                |              80 |
| S₄ mandats          | `min(100 ; 9 × 10)`                                |              90 |
| S₅ visites          | 5 → tranche 4-6                                    |              80 |
| **2. Performance**  | `0,25×40 + 0,10×100 + 0,25×80 + 0,15×90 + 0,25×80` |  **73,5 / 100** |
| **3. Tranche**      | 420 000 ∈ [350 000 ; 500 000[                      |            40 % |
| 4a. Ancienneté      | `min(2 % × 3 ; 10 %)`                              |            +6 % |
| 4b. Performance     | `(73,5 − 50) / 50 × 20 %`                          |          +9,4 % |
| **4. Taux final**   | `40 % × (1 + 0,06 + 0,094)` = 40 % × 1,154         |     **46,16 %** |
| **5. Rémunération** | `46,16 % × 13 500`                                 |  **6 231,60 €** |
| Marge entreprise    | `13 500 − 6 231,60`                                |      7 268,40 € |

**Pourquoi le renouvellement est indispensable.** Un mandat de recherche vaut six mois. Signé le 14/11/2025 et jamais renouvelé, il expirait le 14/05/2026 — soit 77 jours avant l'acte : le droit à rémunération serait resté **fermé** et le montant dû **nul**, quel que soit le travail accompli. Le renouvellement du 14/05/2026 ouvre une nouvelle période de six mois, jusqu'au 14/11/2026. Le délai de 258 jours, lui, se compte depuis la signature d'origine.

**Lecture de contrôle.** La rémunération de Bruno représente **1,48 % du prix du bien** (6 231,60 / 420 000). C'est l'ordre de grandeur attendu pour un chasseur, et c'est le chiffre à comparer aux 2,50–3,25 % de la colonne `taux_commission` de la base existante — voir ci-dessous.

---

## 11. Conséquences sur le modèle de données

Chaque règle ci-dessus contraint le modèle cible — c'est à vous de dire comment, et de le justifier dans votre MCD. Trois questions à trancher :

1. **Un barème qui varie dans le temps et d'un chasseur à l'autre** : quelle structure de données porte ces trois dimensions (qui, quand, quelle tranche) sans les écraser ?
2. **Le fixe et le pourcentage des honoraires** changent eux aussi : où vivent-ils, et comment sait-on quel jeu de paramètres s'appliquait à une vente donnée ?
3. **Un paiement doit rester explicable cinq ans plus tard**, même si le barème a changé entre-temps : que devez-vous figer au moment du calcul, plutôt que de le recalculer à l'affichage ?

> Aucune de ces réponses ne vous est donnée. Elles se déduisent des règles ci-dessus, et se défendent à l'oral.

---

## 12. Anomalies à instruire

Ce document vous donne les règles métier ; **il ne vous donne pas l'audit**. À vous de constater ce que le schéma existant ne peut pas représenter, de le **prouver** par une requête ou un extrait de données, de qualifier et prioriser chaque anomalie — puis de dire ce que vous en faites. La trame est dans [`REGISTRE-ANOMALIES.md`](./REGISTRE-ANOMALIES.md).

---

## 13. Décisions à trancher

À porter au [`JOURNAL-DE-DECISIONS.md`](./JOURNAL-DE-DECISIONS.md) une fois arbitrées, et à documenter dans la [`MATRICE-DECISION.md`](./MATRICE-DECISION.md) si plusieurs options se valent.

| #  | Question                                                                     | Proposition de ce document                             |
|----|------------------------------------------------------------------------------|--------------------------------------------------------|
| D1 | Quelles valeurs pour `F` et `t` ?                                            | 3 000 € + 2,5 %                                        |
| D2 | Mandat non-exclusif, client trouvant seul : rien, ou indemnité forfaitaire ? | Rien (R = 0), mais motif tracé                         |
| D3 | Barème par palier ou progressif par tranches ?                               | Par palier, conforme à la lettre du scénario `@bareme` |
| D4 | Quelle fenêtre pour les critères de volume ?                                 | 12 mois glissants                                      |
| D5 | Conserver S₃ et S₄ séparés, ou introduire le taux de transformation ?        | Séparés, fidèles au Readme                             |
| D6 | Quels poids pour les cinq critères ?                                         | 25 / 10 / 25 / 15 / 25                                 |
| D7 | Quelle amplitude pour l'ancienneté et la performance ?                       | +10 % max et ±20 %                                     |
| D8 | Le plancher de 20 % doit-il rester alors qu'il ne mord jamais ?              | Oui, garde-fou pour les révisions futures              |
| D9 | Qui peut créer un barème nominatif, et avec quelle validation ?              | À définir dans le [`RACI.md`](./RACI.md)               |

---

## 14. De la règle au code — ce que vous devez décider

Une règle métier n'est complètement comprise que lorsqu'on a essayé de l'implémenter. **L'implémentation n'est pas fournie** : c'est votre travail, et c'est ce qui vous permettra de la défendre.

Trois pièges à connaître avant de vous y mettre :

* **Le type de nombre.** Un centime d'écart sur un virement est un litige. Les types à virgule flottante introduisent des erreurs d'arrondi systématiques : renseignez-vous sur les types décimaux de votre langage et de votre SGBD.
* **Le sens de l'arrondi.** « Au plus proche » et « au demi supérieur » ne donnent pas le même résultat, et ce n'est pas la même règle selon ce qu'on arrondit (un montant, un taux, une durée). Écrivez la règle que vous retenez.
* **La cohérence avec les exemples.** Chaque exemple chiffré ou scénario Gherkin que vous produisez doit être rejouable par votre code — et inversement. Un exemple qui ne passe pas est soit un bug, soit une règle mal comprise : tranchez.

