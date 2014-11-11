Group data is a single record -

```
{
    "id": "text",
    "public_id": "text",
    "name": "optional text",
    "gene_count": number,
    "species_count": number,
    "functional_category": [link1, link2, ...],
    "biological_process": [link1, link2, ...],
    "cellular_component": [link1, link2, ...],
    "molecular_function": [link1, link2, ...],
    "interpro_domains": [link1, link2, ...],
    "phenotype_data": [link1, link2, ...],
    "gene_architecture": {...},
    "phyletic_profile": {...},
    "evolutionary_rate": number
}
```

### Functional Category

array of [[Generic links]]  ???

### Biological Process

array of [[Generic links]]

### Cellular Component

array of [[Generic links]]

### Molecular Function

array of [[Generic links]]

### InterPro domains

array of [[Generic links]]

### Phenotype data

array of [[Generic links]]  ???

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
