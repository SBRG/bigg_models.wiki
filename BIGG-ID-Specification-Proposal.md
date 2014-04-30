Components of a BIGG id:

```<<prefix>> _ <<abbreviation>> _ <<compartment code>>```

Prefixes:

- **r**: reaction
- **m**: metabolite
- ```[rm]```
- NOTE: Do we want to have the id entity use r and m, and just remove them when constructing the model, or have them just as ```<<abbreviation>> _ <<compartment code>>``` and add the prefix when they are put into SBML models? Also SBML id's use capital letters (R & M) in some models.

Abbreviations:

- Only contain upper ~~and lowercase~~ letters, numbers, and underscores
- ```[a-zA-Z0-9_]+```
- Replace a dash with two underscores. For example, ```ala-L``` should be written is ```ala__L```

Compartment codes:

- one or two characters in length, and contain only lowercase letters and numbers
- ```[a-z0-9_]{1,2}```