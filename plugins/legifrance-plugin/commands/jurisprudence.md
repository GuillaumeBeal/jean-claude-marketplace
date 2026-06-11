---
name: jurisprudence
description: "Rechercher de la jurisprudence française : Cour de cassation, Conseil d'État, Conseil constitutionnel. Par thème, numéro de pourvoi, ECLI, ou domaine juridique sur une période."
---

# /jurisprudence — Recherche de jurisprudence

Recherche de décisions de justice françaises via le MCP Légifrance.

**Règle d'or — hiérarchie des juridictions** : ne jamais conclure sur la seule base d'une décision de cour d'appel ou de première instance. Toujours (1) chercher la position de la Cour de cassation / du Conseil d'État, (2) vérifier le devenir de toute décision du fond avant de la citer, (3) dire explicitement quand la juridiction suprême ne s'est pas prononcée.

## Workflow

### Par thème / mots-clés (protocole hiérarchique)
1. Qualifier la question en notions juridiques ; déterminer l'ordre : judiciaire (`JURI`), administratif (`CETAT`), constitutionnel (`CONSTIT`)
2. **Recherche hiérarchisée** — si l'outil est disponible :
```
search_jurisprudence(motsCles: "<notions juridiques>", ordre: "judiciaire")
```
→ classement par niveau (cassation / appel / premier degré), escalade automatique vers la juridiction suprême, répartition par juridiction. Sinon, fallback `search_texts` en deux passes :
```
# Passe 1 — la Cour de cassation s'est-elle prononcée ?
search_texts(fond: "JURI", recherche: {
  champs: [{typeChamp: "ALL", criteres: [{
    typeRecherche: "TOUS_LES_MOTS_DANS_UN_CHAMP",
    valeur: "<mots-clés>", operateur: "ET"
  }], operateur: "ET"}],
  filtres: [{facette: "JURIDICTION_JUDICIAIRE", valeurs: ["Cour de cassation"]}],
  operateur: "ET", pageNumber: 1, pageSize: 10,
  sort: "PERTINENCE", typePagination: "DEFAUT"
})
# Passe 2 — paysage du fond : même recherche sans le filtre, lire `facets`
```
3. `get_jurisprudence(textId: "JURITEXT...")` pour le texte complet — **lire avant de citer**
4. **Devenir de toute décision du fond à citer** :
```
get_jurisprudence_chain(textId: "JURITEXT...")
```
→ pourvoi trouvé (cassation ? rejet ?) ou aucun pourvoi retrouvé (≠ certitude : délais, non-admission). Fallback manuel : `search_texts` fond=JURI, facette `DATE_DECISION_ATTAQUEE` = date de la décision + mots-clés « cour d'appel <ville> », puis lire le champ `solution` de l'arrêt trouvé.
5. Optionnel : `get_jurisprudence_classification(textId: "JURITEXT...")` pour le plan de classement

### Par numéro de pourvoi
```
search_texts(fond: "JURI", recherche: {
  champs: [{typeChamp: "NUM_AFFAIRE", criteres: [{
    typeRecherche: "EXPRESSION_EXACTE", valeur: "21-12.345", operateur: "ET"
  }], operateur: "ET"}],
  operateur: "ET", pageNumber: 1, pageSize: 5,
  sort: "PERTINENCE", typePagination: "DEFAUT"
})
```

### Par ECLI
```
search_texts(fond: "JURI", recherche: {
  champs: [{typeChamp: "ECLI", criteres: [{
    typeRecherche: "EXPRESSION_EXACTE", valeur: "ECLI:FR:CCASS:2021:...", operateur: "ET"
  }], operateur: "ET"}],
  operateur: "ET", pageNumber: 1, pageSize: 5,
  sort: "PERTINENCE", typePagination: "DEFAUT"
})
```

### Approche graph-first (sujet conceptuel)
```
query_legal_graph(concept: "<concept juridique>")
```
Si le graphe retourne des décisions → accès direct via `get_jurisprudence`.

## Filtres utiles

| Filtre | Facette | Valeurs |
|--------|---------|---------|
| Juridiction | `JURIDICTION_JUDICIAIRE` | `COUR_CASSATION`, `COURS_APPEL` |
| Formation Cass. | `CASSATION_FORMATION` | `CHAMBRE_CIVILE_1`, `CHAMBRE_CIVILE_2`, `CHAMBRE_CIVILE_3`, `CHAMBRE_COMMERCIALE`, `CHAMBRE_SOCIALE`, `CHAMBRE_CRIMINELLE` |
| Bulletin | `CASSATION_TYPE_PUBLICATION_BULLETIN` | `T` pour arrêts publiés |

## Fonds par juridiction

- **JURI** : Cour de cassation, cours d'appel, tribunaux judiciaires
- **CETAT** : Conseil d'État, cours administratives d'appel, tribunaux administratifs
- **CONSTIT** : Conseil constitutionnel (QPC, DC)
- **JUFI** : Juridictions de première instance

## Réponse attendue

- **Degré de certitude annoncé** : « position constante de la Cour de cassation » / « tendance des juges du fond, non confirmée par la Cour de cassation » / « question non tranchée »
- Citation complète : `Cass. [formation], [date], n° [pourvoi], [publication]`
- Solution (cassation, rejet, annulation...)
- Résumé et motifs principaux
- ECLI
- Articles visés (et leur état de vigueur)
- Identifiant Légifrance (JURITEXT...) + URL
- Pour toute décision du fond citée : son devenir vérifié (pourvoi ? cassée ? confirmée ?)
