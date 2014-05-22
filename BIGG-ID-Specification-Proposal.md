### Components of a BIGG id:

```<<prefix>> _ <<abbreviation>> _ <<compartment code>>```

### Prefixes:

- **r**: reaction
- **m**: metabolite
- ```[rm]```
- NOTE: Do we want to have the id entity use r and m, and just remove them when constructing the model, or have them just as ```<<abbreviation>> _ <<compartment code>>``` and add the prefix when they are put into SBML models? Also SBML id's use capital letters (```[RM]```).

### Abbreviations:

- Only contain upper and lowercase letters, numbers, and underscores
- ```[a-zA-Z0-9_]+```
- Replace a dash with two underscores. For example, ```ala-L``` should be written as ```ala__L```
- Reactions should be all uppercase. Metabolites should be primarily lowercase, but uppercase letters are allowed (```ala__L``` is preferred to ```ALA__L```).

### Compartment codes:

- one or two characters in length, and contain only lowercase letters and numbers
- ```[a-z0-9_]{1,2}```

### Valid characters:

The following characters are valid in a BIGG ID: lowercase letters `[a-z]`, uppercase letters `[A-Z]`, digits `[0-9]`, and underscore `_`.