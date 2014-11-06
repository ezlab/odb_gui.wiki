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
`type` attribute defines how the link URL, title and text are rendered
- text - no link url, just the text is rendered
- generic - `{{param}}`
- amigo - `http://amigo.geneontology.org/cgi-bin/amigo/term_details?term={{id}}`
- interpro - `http://www.ebi.ac.uk/interpro/entry/{{id}}`
- ensembl - `http://www.ensembl.org/{{param}}/Gene/Summary?g={{id}}`
- metazoa - `http://metazoa.ensembl.org/{{param}}/Gene/Summary?g={{id}}`
- vectorbase - `http://www.vectorbase.org/{{param}}/Gene/Summary?db=core;g={{id}}`
- uniprot - `http://www.uniprot.org/uniprot/?query={{id}}`
- taxonomy - `http://uniprot.org/taxonomy/?query={{param}}&sort=score`
- omim
- ncbi
- jgi
- bogas
- wfleabase
- flybase
etc.
