Generic link structure is shared by multiple data types:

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

[[Alternative link format]]