The species tree has two types of nodes - species (leaf) and clade (folder). The data is an array of top-level clades -

```

"data": [clade1, clade2, ...]

```

### Clade (folder) 

```
{
    "id": "unique text",
    "name": "text",
    "alias": "optional text",
    "count": number,
    "children": [array of child nodes]
}
```
`alias` field may have optional 'example' text


### Species (leaf)

```
{
    "id": "unique text",
    "name": "text",
    "alias": "optional text"
}

```
`name` - Latin name, `alias` - English name