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

### InterPro domains

array of [generic links](#generic-link)

### Phenotype data

??? TBD



### Generic Link

``` 
{
    "id": "text",
    "name": "optional text",
    "description": "optional text",
    "count": optional number,
    "type": "text",
    "param": "optional text"
}
```
`type` is one of the following
- generic
- amigo
- interpro
- ensembl
- uniprot
- taxonomy
- omim
- ncbi
- metazoa
- jgi
- vectorbase
- bogas
- wfleabase
- flybase
etc.
