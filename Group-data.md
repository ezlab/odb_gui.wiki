Group data is a single record -

```
{
    "id": "text",
    "name": "optional text",
    "gene_count": number,
    "species_count": number,
    "functional_category": {...},
    "gene_onthologies": [...],
    "interpro_domains": [...],
    "phenotype_data": {...},
    "gene_architecture": {...},
    "phyletic_profile": {...},
    "evolutionary_rate": number
}

```

### Functional Category

??? TBD

### Gene Onthologies

Array of optional sections (Biological Process, Cellular Component, Molecular Function). Each section is a name and an array of [[Generic links]]:

```
{
    "name": "text",
    "items": [link1, link2, ...]
}
```

### InterPro domains

array of [[Generic links]]

### Phenotype data

??? TBD

### Gene architecture

```
{
    "protein_length": {
        "median": number,
        "stdev": number
    },

    "exon_counts": {
        "median": number,
        "stdev": number
    },
}

```


### Phyletic profile

```
{
    "species_count": number,
    "present_in": number,
    "single_copy": number,
    "multi_copy": number
}
```
