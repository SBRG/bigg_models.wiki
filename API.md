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

```['PGI', 'FBA', ...]```

- api/models/iJO1366/reactions/FBA

```
{'id': FBA,
'name': 'fructose-bisphosphate aldolase',
'reaction_string': '1.0 fdp_c -> 1.0 dhap_c + 1.0 g3p_c' // model.reactions.FBA.build_reaction_string()
```
- api/models/iJO1366/genes

```['b001', 'b002', ...]```

