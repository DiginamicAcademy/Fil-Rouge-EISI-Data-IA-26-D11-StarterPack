# 🗂️ Registre des anomalies — trame

> **Fiche + modèle.** Le registre est la **pièce n°2** du dossier technique et opérationnel. Il ne consiste pas à recopier les annotations laissées dans les fixtures, mais à **les instruire** : dire pour chacune si elle est fondée, de quel type de défaut il s'agit, quelle en est la preuve, et **ce que vous décidez d'en faire**. Voir [`TRACABILITE-COMPETENCES.md`](./TRACABILITE-COMPETENCES.md) et [`Readme.md`](../Readme.md).

## À quoi ça sert

Un audit n'est pas un inventaire. Une liste d'observations sans qualification ni décision ne dit rien au client : elle ne l'aide ni à arbitrer, ni à budgéter, ni à savoir ce qui casse demain. Le registre sert à **transformer des remarques en décisions argumentées**.

> 🧠 Le réflexe : pour chaque ligne, deux questions. *« Est-ce vrai ? »* (et le prouve-t-on par une requête ou une donnée ?) puis *« qu'est-ce qu'on en fait ? »*.

## Les trois types de défaut

| Type | Ce qui est en cause | Exemple de question à se poser |
| --- | --- | --- |
| **Structure** | le schéma ne peut pas représenter le besoin | ce que le métier attend peut-il seulement tenir dans ces colonnes ? |
| **Donnée** | le contenu est faux, incohérent ou incomplet | quelle requête le prouve ? combien de lignes sont touchées ? |
| **Règle métier** | la règle existe dans les faits mais n'est écrite nulle part dans le SI | où est-elle conservée aujourd'hui, et qui la connaît ? |

## L'échelle de gravité

Elle doit vous servir à **arbitrer vos efforts**, pas à décorer le tableau.

| Gravité | Sens |
| --- | --- |
| **Critique** | le besoin ne peut pas être satisfait sans corriger — le SI est bloquant |
| **Majeure** | le SI fonctionne, mais produit des résultats faux ou invérifiables |
| **Mineure** | gêne l'exploitation, sans conséquence métier direct |

---

## Modèle à remplir

> L'exemple ci-dessous porte sur un **domaine volontairement neutre** (une médiathèque) : il montre la forme attendue, pas le contenu de votre projet.

| # | Source | Constat | Fondée ? | Type | Gravité | Preuve | Suite décidée |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _EX_ | _annotation du consultant_ | _« le champ `date_retour` est du texte libre »_ | _oui_ | _structure_ | _majeure_ | _`SELECT count(*) FROM emprunts WHERE date_retour NOT REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$'` → 42 lignes sur 300_ | _type `DATE` dans le modèle cible + script de reprise avec rejet des 42 lignes invalides_ |
| 1 | | | | | | | |
| 2 | | | | | | | |
| _…_ | | | | | | | |

### Colonne « suite décidée » — les seules issues acceptables

1. **Corrigée par le modèle cible** — précisez où (entité, contrainte, type).
2. **Tranchée dans un cahier des charges** — précisez l'exigence qui la porte (EF-xx, ENF-xx).
3. **Dette assumée** — précisez pourquoi elle n'est pas traitée, et à quelle condition elle deviendrait prioritaire.

Une anomalie sans suite n'est qu'une observation : elle ne compte pas.

---

## Méthode pas à pas

1. **Recenser** toutes les sources : annotations laissées dans les fichiers, mais aussi ce que vous constatez vous-même en interrogeant les données.
2. **Prouver** chaque constat par une requête ou un extrait — sans preuve, ce n'est pas un constat, c'est une impression.
3. **Qualifier et prioriser** : type, gravité.
4. **Décider** d'une suite, et l'écrire.
5. **Vérifier votre registre** : une anomalie critique sans correction dans le modèle ou dans un cahier des charges est soit une erreur, soit une dette non assumée.

> ⚠️ **Ce que la correction regarde** : la suite donnée à chaque anomalie, et la preuve. Une annotation « partiellement non fondée » **avec argumentation** vaut mieux qu'une adhésion systématique — le consultant qui a laissé ces remarques n'était pas infaillible, et le jury attend que vous le disiez quand c'est le cas.

> 💡 **À l'oral** : « pourquoi cette gravité ? » et « qu'est-ce que ça change dans votre modèle ? » sont les deux questions qui tombent le plus souvent. Un registre où tout est « critique » ne hiérarchise rien.
