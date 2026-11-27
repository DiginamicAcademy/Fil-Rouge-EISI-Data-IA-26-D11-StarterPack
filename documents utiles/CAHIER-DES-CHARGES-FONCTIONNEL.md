# 📋 Cahier des charges fonctionnel — gabarit

> **Fiche + modèle.** Le CdCF fonctionnel est la **pièce n°5** du dossier technique et opérationnel. Il dit **ce que le système doit faire** ; le cahier des charges *technique* dit **comment il doit le faire** et sous quelles contraintes. Ce sont **deux documents distincts** ([`Readme.md`](../Readme.md)) : les fusionner fait perdre la traçabilité des deux.

## À quoi ça sert

Un CdCF fonctionnel n'est pas un roman du besoin : c'est un **contrat vérifiable**. Chaque exigence qu'il contient doit pouvoir être confrontée à un test, le jour où le système existe — sans quoi elle ne protège ni le client, ni le développeur, ni celui qui recette.

> 🧠 Le réflexe : une exigence qu'on ne peut pas **vérifier** n'est pas une exigence, c'est un souhait.

## La structure attendue

| Section | Ce qu'elle contient |
| --- | --- |
| **1. Périmètre** | ce que le système couvre — et ce qu'il ne couvre pas, explicitement |
| **2. Acteurs** | qui utilise le système, pour quoi faire, avec quels droits |
| **3. Parcours** | les enchaînements d'étapes, acteur par acteur, du déclencheur au résultat |
| **4. Règles métier** | les règles que le système doit faire respecter (elles viennent du métier, pas de la technique) |
| **5. Exigences fonctionnelles** | la liste numérotée, chacune avec son test associé |

## L'anatomie d'une exigence testable

Une exigence se lit comme un cas de test : **un acteur**, **une action**, **une condition**, **un résultat observable**.

| ❌ Non testable | ✅ Testable |
| --- | --- |
| « Le système doit être rapide » | « Pour un utilisateur disposant de moins de 50 dossiers, l'affichage de la liste des dossiers prend moins de 2 secondes » |
| « Le système gère les droits » | « Un utilisateur non authentifié qui demande la fiche d'un tiers reçoit un refus et n'obtient aucune donnée » |
| « Le système doit être ergonomique » | « La création d'un dossier se fait en un seul écran, sans ressaisie des informations déjà connues » |

---

## Modèle à remplir

> L'exemple ci-dessous porte sur un **domaine volontairement neutre** (une médiathèque) : il montre la forme attendue, pas vos exigences.

| ID | Acteur | Énoncé de l'exigence | Condition | Résultat attendu | Test associé | Priorité |
| --- | --- | --- | --- | --- | --- | --- |
| _EF-01_ | _adhérent_ | _emprunter un ouvrage disponible_ | _l'ouvrage est disponible et l'adhérent a moins de 5 emprunts en cours_ | _un emprunt est créé, la date de retour est fixée à J+21_ | _T03_ | _haute_ |
| EF-02 | | | | | | |
| EF-03 | | | | | | |
| _…_ | | | | | | |

### Le tableau des acteurs

| Acteur | Rôle | Ce qu'il peut faire | Ce qu'il ne peut pas faire |
| --- | --- | --- | --- |
| | | | |

### Le tableau des règles métier

| # | Règle | Source (qui la porte, où est-elle écrite aujourd'hui) | Exigence(s) qui l'applique(nt) |
| --- | --- | --- | --- |
| R1 | | | |

---

## Méthode pas à pas

1. **Délimiter le périmètre** avant d'écrire quoi que ce soit — un CdCF sans hors-périmètre grossit jusqu'à l'infini.
2. **Lister les acteurs** et ce qui les distingue (droits, responsabilités).
3. **Dérouler les parcours** sans se soucier de l'écran : d'abord les étapes, ensuite l'interface.
4. **Formaliser les règles** que le métier applique déjà — y compris celles qui ne sont écrites nulle part aujourd'hui.
5. **Numéroter les exigences** et, pour chacune, écrire le test qui la vérifierait.
6. **Relire en recette** : si vous ne savez pas dire « c'est fait » ou « ce n'est pas fait », l'exigence est à réécrire.

> ⚠️ **Ce que la correction regarde** : la **numérotation** (une exigence sans identifiant ne se cite ni en recette ni en soutenance), la **testabilité** de chaque énoncé, et le **rattachement** de chaque règle métier à au moins une exigence. Un CdCF qui recopie le parcours en prose ne démontre rien.

> 💡 **À l'oral** : « montrez-moi l'exigence qui couvre ce point » est la question qui départage. Si vous devez répondre « c'est dans le texte, page 4 », c'est qu'elle n'est pas numérotée.
