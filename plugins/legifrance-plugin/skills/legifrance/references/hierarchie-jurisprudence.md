# Hiérarchie des juridictions — protocole de recherche jurisprudentielle

**Le réflexe à bannir** : trouver une décision qui « colle » aux mots-clés (souvent une cour d'appel ou un jugement de première instance), la citer, s'arrêter là. C'est le comportement d'un stagiaire. Une décision du fond est une solution d'espèce : elle peut avoir été cassée, infirmée, ou contredite par la Cour de cassation — la citer sans vérification expose à un conseil faux.

## Poids d'un précédent

| Rang | Juridiction | Poids | Réflexe |
|------|-------------|-------|---------|
| 1 | Cour de cassation (Ass. plén. > ch. mixte > chambre), Conseil d'État (Ass. > Section > chambres), Conseil constitutionnel | Fixe l'état du droit | Vérifier seulement les revirements postérieurs |
| 2 | Cours d'appel, CAA | Solution d'espèce, tendance du fond | **Vérifier le pourvoi** avant de citer |
| 3 | TJ, prud'hommes, trib. commerce, TA… | Signal faible | **Vérifier l'appel** ; ne jamais en faire l'état du droit |

Pondérations supplémentaires : publié au Bulletin / Recueil Lebon > inédit ; formation solennelle > chambre ordinaire ; décision récente > ancienne (revirements) ; série concordante de cours d'appel > arrêt isolé.

## Protocole (6 étapes)

### 1. Qualifier la question de droit
Reformuler en notions juridiques (pas les mots du client) : fondement textuel probable, branche du droit, ordre de juridiction compétent (judiciaire → fond `JURI`, administratif → `CETAT`, constitutionnel → `CONSTIT`).

### 2. Textes d'abord (hiérarchie des normes)
La jurisprudence interprète un texte : identifier l'article applicable (`get_article`), vérifier son état (`VIGUEUR`/`ABROGE`) **à la date des faits** (`search_nearest_version` pour le droit applicable à une date passée). Un arrêt rendu sous l'empire d'un texte abrogé peut être obsolète.

### 3. Recherche hiérarchisée
**Avec le serveur à jour** : `search_jurisprudence(motsCles, ordre, ...)` — classement par niveau, escalade automatique vers la juridiction suprême, répartition par juridiction dans la réponse.

**Fallback (serveur sans `search_jurisprudence`)** : deux passes avec `search_texts` :
```
Passe 1 — la juridiction suprême s'est-elle prononcée ?
search_texts(fond: "JURI", recherche: {... filtres: [
  {facette: "JURIDICTION_JUDICIAIRE", valeurs: ["Cour de cassation"]}  // libellé exact : lire les facets de la réponse
]})

Passe 2 — seulement si besoin du paysage du fond :
même recherche sans le filtre, lire le champ facets[JURIDICTION_JUDICIAIRE]
pour connaître la répartition Cass / CA / 1er degré.
```
En administratif : facette `JURIDICTION_NATURE`, fond `CETAT`.
Si zéro résultat en passe 1 : reformuler (synonymes juridiques, visa d'article), élargir la période — et si toujours rien, **le dire** (« la question ne semble pas tranchée par la Cour de cassation »).

### 4. Vérifier le devenir de toute décision du fond
**Avec le serveur à jour** : `get_jurisprudence_chain(textId)` → pourvoi trouvé (cassation ? rejet ?) ou non, avec mise en garde sur les limites.

**Fallback manuel** : chercher un arrêt de cassation attaquant la décision :
```
search_texts(fond: "JURI", recherche: {
  champs: [{typeChamp: "ALL", criteres: [{typeRecherche: "TOUS_LES_MOTS_DANS_UN_CHAMP",
    valeur: "cour d'appel <ville>", operateur: "ET"}], operateur: "ET"}],
  filtres: [{facette: "DATE_DECISION_ATTAQUEE",
             dates: {start: "<date de la décision>", end: "<date de la décision>"}}],
  ...sort: "DATE_ASC"})
```
Lire ensuite l'arrêt trouvé (`get_jurisprudence`) : champ `solution` (« Cassation », « Rejet »…).
**Toujours rappeler la limite** : absence de pourvoi retrouvé ≠ décision définitive (délais, non-admission, fonds incomplets).

### 5. Croiser et pondérer
- Lire le texte intégral des décisions retenues avant de les citer (`get_jurisprudence`) — jamais sur le seul titre.
- En matière fiscale/sociale, croiser avec la doctrine opposable (MCP BOFiP / BOSS) : elle peut neutraliser ou prolonger la jurisprudence.
- Chercher la jurisprudence postérieure à l'arrêt de principe retenu (revirement ?) : même recherche bornée `dateDebut` = date de l'arrêt.

### 6. Restituer en note de recherche
Structure cible (niveau cabinet d'affaires) :
1. **Réponse** en 2-3 phrases avec degré de certitude explicite (« position constante de la Cour de cassation » / « simple tendance des juges du fond » / « question non tranchée »).
2. **Textes applicables** (état, version, date).
3. **Jurisprudence** par niveau : d'abord la juridiction suprême (citation complète : `Cass. soc., 10 nov. 2021, n° 20-12.604, publié`), puis le fond *uniquement* en illustration, chaque décision du fond accompagnée de son devenir vérifié.
4. **Points ouverts / risques** : divergences entre chambres ou cours, pourvoi pendant, réforme en cours.
5. **Sources** : identifiants Légifrance + URLs, date de consultation.

Ce qu'on ne fait jamais : citer une décision non lue ; présenter un arrêt d'appel comme « la jurisprudence » ; taire l'absence de position de la Cour de cassation ; citer sans date ni numéro.
