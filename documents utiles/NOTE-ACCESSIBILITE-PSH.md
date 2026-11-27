# ♿ Note d'accessibilité (PSH) — trame

> **Fiche + modèle.** L'accessibilité est une **exigence transverse imposée** par le référentiel (blocs **BC02** et **BC03**), et l'une des quatre notes transverses du dossier technique et opérationnel. Elle porte sur l'**espace acquéreur** du site — le parcours du particulier décrit dans le [`Readme.md`](../Readme.md).

## À quoi ça sert

Une interface qui suppose une souris, une bonne vue et des doigts fins exclut une partie des utilisateurs — et expose l'entreprise à des obligations légales. Accessibiliser n'est pas « faire joli » : c'est rendre le service utilisable **par tout le monde**, y compris au clavier, au lecteur d'écran, sur petit écran, en plein soleil.

> 🧠 Le réflexe : ne pas se demander « comment rendre ceci accessible ? » après coup, mais « qui est-ce que je laisse dehors en concevant comme ça ? ».

## Le périmètre

L'espace acquéreur, c'est-à-dire **le parcours du particulier** : dépose de la demande, consultation des biens proposés, demande de visite, suivi du mandat. Le parcours du chasseur (back-office) n'est pas le sujet principal, mais les mêmes principes s'y appliquent.

## Les quatre familles à couvrir au minimum

| Famille | Ce que ça recouvre concrètement |
| --- | --- |
| **Contraste** | lisibilité du texte et des éléments d'interface, y compris hors zone éclairée et pour les daltonismes |
| **Navigation clavier** | tout ce qui se fait à la souris doit se faire au clavier ; ordre logique, focus visible |
| **Taille des cibles** | zones cliquables assez grandes et espacées — déterminant sur mobile |
| **Alternatives textuelles** | ce qui est porté par une image, une icône ou une couleur doit avoir un équivalent textuel |

---

## Modèle à remplir

> L'exemple ci-dessous porte sur une **interface neutre** (un formulaire d'inscription générique) : il montre la forme attendue, pas vos réponses.

| Critère | Constat sur l'existant / le prévu | Préconisation | Priorité | Effort |
| --- | --- | --- | --- | --- |
| _Contraste_ | _le libellé d'aide est en gris clair sur fond blanc_ | _passer au niveau AA du référentiel de contraste_ | _haute_ | _faible_ |
| Navigation clavier | | | | |
| Taille des cibles | | | | |
| Alternatives textuelles | | | | |
| _autre (précisez)_ | | | | |

### Pour chaque préconisation, dites

- **ce qui se passerait sans elle** (qui est bloqué, et comment) ;
- **ce que ça coûte** : une décision de conception, une ligne de code, un contenu à rédiger ;
- **comment on vérifierait** que c'est tenu (un test manuel, un outil, une revue).

---

## Méthode pas à pas

1. **Décrire le parcours** de l'acquéreur, étape par étape.
2. **Passer chaque étape** au crible des quatre familles.
3. **Préconiser** — une mesure concrète par problème, pas un vœu.
4. **Prioriser** : ce qui exclut complètement un utilisateur passe avant ce qui le gêne.
5. **Se relire en se mettant à la place** d'un utilisateur qui ne voit pas l'écran ou n'utilise pas de souris.

> ⚠️ **Ce que la correction regarde** : des préconisations **situées** sur votre projet, pas un rappel de cours. « Prévoir des alternatives textuelles » ne vaut rien ; « les photos de biens portent une description qui dit la pièce, la surface et l'orientation, pas `photo1.jpg` » vaut la note.

> 💡 **À l'oral** : on vous demandera de citer **une** mesure et de dire ce qu'elle change pour un utilisateur précis. Préparez-en une, concrète.
