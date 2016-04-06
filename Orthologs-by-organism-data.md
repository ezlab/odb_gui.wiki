Array of orthologs by organism records -

```
data: [rec1, rec2, ...]
```

Single record - 

```
{
    "organism": link,
    "genes": [gene1, gene2, ...]
    "species_statistics": {
         mapping_type: chr,
         genes_count: int,
         in_clusters_count: int
    }
}

```

### Gene

```
{
    "gene_id": link,
    "uniprot": link,
    "description": "text",
    "synonyms": link,
    "phenotypes": link,
    "aas": number,
    "exons": number,
    "interpro": [link1, link2, ...]
}
```


see [[Generic links]] for the link data type
