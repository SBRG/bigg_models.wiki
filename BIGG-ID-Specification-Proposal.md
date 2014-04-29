Components of a BIGG id:

<<prefix>> _ <<abbreviation>> _ <<compartment code>>

Prefixes:

- **r**: reaction
- **m**: metabolite
- ```[rm]```

Abbreviations:

- Only contain upper and lowercase letters, numbers, and underscores
    - ```[a-zA-Z0-9_]+```

Compartment codes:

- one or two characters in length, and contain only lowercase letters and numbers
    - ```[a-z0-9_]{1,2}```