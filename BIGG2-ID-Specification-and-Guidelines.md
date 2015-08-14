# _**This document has not been finalized.**_

### Why use BiGG2 IDs?

- They are human readable
- They are short and memorable
- They are well-defined and compatible with other specifications (e.g. SBML)

### Components of a BIGG2 ID:

If there is no defined compartment (universal metabolites and reactions):

```
[prefix]_[abbreviation]
```

If there is a defined compartment (compartmentalized metabolites, exchange reactions):

```
[prefix]_[abbreviation]_[compartment code]
```

If there is a defined tissue, this can also be appended after an underscore. Tissue codes are differentiated from compartment codes by enforcing that tissue codes start with an *uppercase* letter and compartment codes start with a *lowercase* letter.

```
[prefix]_[abbreviation]_[compartment code]_[tissue code]
```

### Prefixes:

- **R**: reaction
- **M**: metabolite
- `/[RM]/`
- NOTE: Do we want to have the id entity use R and M, and just remove them when constructing the model, or have them just as `[abbreviation]_[compartment code]` and add the prefix when they are put into SBML models? Also SBML id's use capital letters (`/[RM]/`).

### Abbreviations:

- Only contain upper and lowercase letters, numbers, and underscores
- `/[a-zA-Z0-9][a-zA-Z0-9_]+[a-zA-Z0-9]/`, only ASCII and do not start or end with underscore(s)
- When converting old BIGG IDs to BIGG2 IDs, replace a dash with two underscores. For example, `ala-L` becomes `ala__L`. 
- Reactions should be all uppercase. Metabolites should be primarily lowercase, but uppercase letters are allowed (`ala__L` is preferred to `ALA__L`).

### Length

Abbreviation length should be between 3 and 10 characters. [Should we enforce this?]

### Compartment codes

- one or two characters in length, and contain only lowercase letters and numbers, and must begin with a lowercase letter.
- `/[a-z][a-z0-9]?/`

### Tissue-type codes

- one or two characters in length, and contain only uppercase letters and numbers, and must begin with an uppercase letter.
- `/[A-Z][A-Z0-9]?/`

### Regular expression

The following expression should work for reactions and metabolites:

`/^([RM])_([a-zA-Z][a-zA-Z0-9_]+)(?:_([a-z][a-z0-9]?))?(?:_([A-Z][A-Z0-9]?))?$/`

- group 1: prefix
- group 2: abbreviation
- group 3: compartment code or null
- group 4: tissue code or null

### Boundary reactions (pseudoreactions)

The only reactions that are not required to be mass balanced are _boundary reactions_. These reactions must be in one of these categories:

1. Exchange reactions. These have a single metabolite, and their BIGG2 IDs must begin with `EX_`.

1. Demand reactions. These have a single metabolite, and their BIGG2 IDs must begin with `DM_`.

1. Biomass reactions. These have many metabolites, but all stoichiometric coefficients are negative, and their BIGG2 IDs must match `/.*biomass.*/i`.

1. `ATPM` is a special reaction representing the fixed non-growth associated ATP maintentance.

### Uniqueness

- Metabolite abbreviations are specific to the metabolite [SMILES](http://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) string. Thus, metabolites in different models but with the same SMILES string will always have the same BIGG2 abbreviation. [NOTE: This is not quite true. We need to follow up and clarify what it means to be a unique metabolite.]

- Reaction abbreviations are specific to the reaction stoichiometry. Thus, reactions in different models but with the same stoichiometry will always have the same BIGG2 abbreviation.

- Similar reactions should have similar IDs. For example, glutamate dehydrogenase using NADPH vs. glutamate dehydrogenase using NADH only differs by one letter: GLUDy vs. GLUDx.

### Old and new IDs

Models that already have BIGG IDs can be re-annotated with BIGG2 IDs. This way, old reactions with BIGG IDs that do not match the new BIGG2 specification can maintain backward compatibility with old BIGG IDs.

### Compartment list

http://bigg.ucsd.edu/compartments