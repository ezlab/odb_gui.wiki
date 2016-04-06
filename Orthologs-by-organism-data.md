Array of orthologs by organism records -

```
data: [rec1, rec2, ...]
```

Single record - 

```
{
    "organism": link,
    "genes": [gene1, gene2, ...]
    "species_statistics": { ... }
}
```

The "species_statistics" record contains

```
   "mapping_type"     : char   "M" => mapped, "C" => clustered, "U" => user mapped
   "genes_count"      : int    nr of genes
   "in_clusters_count": int
```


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
