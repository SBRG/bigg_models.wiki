### Why use BiGG2 IDs?

- They are human readable
- They are short and memorable
- They are well-defined and compatible with other specifications (e.g. SBML)
- They are available at http://bigg.ucsd.edu

### Components of a BIGG 2 ID:

For a reaction, universal metabolite, or gene, a BiGG ID has two parts, a prefix and an abbreviation. The prefix exists for compatibility with standards like SBML that disallow a number at the beginning of an identifier. Many tools (BiGG 2, COBRApy, Escher) only show the abbreviation, and the prefix is added for exporting to the standards where it is necessary.

```
[prefix]_[abbreviation]
R_GAPD
M_g3p
G_b1779
```

For compartmentalized metabolites, a compartment code is added:

```
[prefix]_[abbreviation]_[compartment code]
M_g3p_c
```

If there is a defined tissue, this can also be appended after an underscore. Tissue codes are differentiated from compartment codes by enforcing that tissue codes start with an *uppercase* letter and compartment codes start with a *lowercase* letter.

```
[prefix]_[abbreviation]_[compartment code]_[tissue code]
M_g3p_c_T1
```

### Prefixes:

- **R**: reaction
- **M**: metabolite
- **G**: gene
- `/[RMG]/`

### Abbreviations:

- Only contain upper and lowercase letters, numbers, and underscores
- `/[a-zA-Z0-9][a-zA-Z0-9_]+[a-zA-Z0-9]/`, only ASCII and do not start or end with underscore(s)
- When converting old BIGG IDs to BIGG2 IDs, replace a dash with two underscores. For example, `ala-L` becomes `ala__L`. 
- Reactions should be all uppercase. Metabolites should be primarily lowercase, but uppercase letters are allowed (`ala__L` is preferred to `ALA__L`).

### Length

Abbreviation length should be between 3 and 60 characters. Short abbreviations are preferred 

### Compartment codes

- One or two characters in length, and contain only lowercase letters and numbers, and must begin with a lowercase letter.
- `/[a-z][a-z0-9]?/`
- A list of compartments can be found at http://bigg.ucsd.edu/compartments

### Tissue-type codes

- One or two characters in length, and contain only uppercase letters and numbers, and must begin with an uppercase letter.
- `/[A-Z][A-Z0-9]?/`

### Regular expression

The following expression should work for reactions, metabolites, and genes:

`/^([RMG])_([a-zA-Z][a-zA-Z0-9_]+)(?:_([a-z][a-z0-9]?))?(?:_([A-Z][A-Z0-9]?))?$/`

- group 1: prefix
- group 2: abbreviation
- group 3: compartment code or null
- group 4: tissue code or null

### Boundary reactions (pseudoreactions)

The only reactions that are not required to be mass balanced are _boundary reactions_. These reactions must be in one of these categories:

1. Exchange reactions. These have a single metabolite, and their BIGG2 IDs must begin with `EX_` followed by the abbreviation of the metabolite that is exchanged. E.g. `EX_glc__D_e`.

1. Demand and sink reactions. These have a single metabolite, and their BIGG2 IDs must begin with `DM_` or `sink_` followed by the abbreviation of the metabolite that is demanded. E.g. `DM_ala__L_c` or `sink_mal_c`.

1. Biomass reactions. These have many metabolites, but all stoichiometric coefficients are negative, and their BIGG2 IDs must match `/.*biomass.*/i`.

1. `ATPM` is a special reaction representing the fixed non-growth associated ATP maintenance.

### Uniqueness

- It is difficult to provide a precise definition of what makes a unique BiGG metabolite. For instance, there is no distinction in BiGG between metabolites based on their protonation state. However, metabolites with different R-groups are generally separate metabolites.

- Reactions are defined by their reaction stoichiometry. Thus, reactions in different models but with the same stoichiometry will always have the same BIGG 2 abbreviation.

- Similar reactions should have similar IDs. For example, glutamate dehydrogenase using NADPH vs. glutamate dehydrogenase using NADH only differs by one letter: GLUDy vs. GLUDx.

### Old and new IDs

Models that already have BIGG IDs can be re-annotated with BIGG2 IDs. This way, old reactions with BIGG IDs that do not match the new BIGG 2 specification can maintain backward compatibility with old BIGG IDs.