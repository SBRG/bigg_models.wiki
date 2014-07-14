- api/models

```["iAF1260", "iJO1366"]```

- api/models/iJO1366
- [LATER] api/models/iJO1366?detail=low

```
{"model": iJO1366,
 "gene_count": 1366,
 "reaction_count": {{reaction_count}},
 "metabolite_count": {{metabolite_count}},
 "gene_count": {{gene_count}}}
```

- [LATER] api/models/iJO1366?detail=full

```
{"model": iJO1366,
 "gene_count": 1366,
 "reaction_count": {{reaction_count}},
 "metabolite_count": {{metabolite_count}},
 "reactions": {{all reactions}},
 "metabolites": {{all metabolites}},
 "genes": {{all genes}},
}
```

- api/models/iJO1366/reactions

```['PGI', 'FBA', ...] // [x.id for x in model.reactions]```

- api/models/iJO1366/reactions/FBA

```
{'id': FBA,
'name': 'fructose-bisphosphate aldolase',
'metabolites': {'dhap_c': 1.0, 'fdp_c': -1.0, 'g3p_c': 1.0}, // model.reactions.get_by_id('FBA')._metabolites
'reversibility': True,
'gene_reaction_rule': "(b0001 and b0002) or (b0003 and b0004)" // model.reactions.get_by_id('FBA').gene_reaction_rule
}
```

- api/models/iJO1366/genes

```['b001', 'b002', ...] // [x.id for x in model.genes]```

- api/models/iJO1366/genes/b1779

```
{'id': 'b1779',
 'reactions': ['ASPK', 'HSDy'] // model.genes.get_by_id('b1779').get_reaction()
}
```

- api/models/iJO1366/metabolites

```['dhap_c', ...] // [x.id for x in model.metabolites]```

- api/models/iJO1366/mteabolites/dhap_c

```
{'id': 'dhap_c',
 'name': 'Dihydroxyacetone phosphate', // model.metabolites.get_by_id('dhap_c').name
 'compartment', // model.metabolites.get_by_id('dhap_c').compartment ---> BROKEN; ZAK will fix this in Theseus
 'formula', // model.metabolites.get_by_id('dhap_c').formula
 'reactions': ['G3PD2', 'FBA', ...] // model.metabolites.get_by_id('dhap_c').get_reaction()
}
```

- api/search?query=fructose

```
[{'type': 'reaction', 'id': 'FBA', 'name': 'fructose-bisphosphate aldolase', 'url': 'api/models/iJO1366/reactions/FBA'},
 {'type': 'metabolite', 'id': 'fru_c', 'name': 'D-Fructose', 'url': 'api/models/iJO1366/metabolites/fru_c'},
 ...
]