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

Array of optional sections (Biological Process, Cellular Component, Molecular Function). Each section is a name and an array of [generic links](#generic-link):

```
{
    "name": "text",
    "items": [link1, link2, ...]
}
```

### Generic Link

``` 
{
    "count": optional number,
    "id": "text",
    "type": "text",
    "param": "optional text",
    "description": "optional text"    
}
```
