The species tree has two types of nodes - species (leaf) and clade (folder). The data is an array of top-level clades -

Each node, including the top one, can have a _mix of nodes and leafs_ as children.

```
"data": [clade1, clade2, …, leaf1, leaf2, ..]

ordering: as it comes from server
```

### Clade (folder) 

```
{
    "id": "unique text",
    "name": "text",
    "alias": "optional text", 
    "examples": "optional text",
    "count": number,
    "children": [array of child nodes/leafs]
}
```
"count" refers to count of all leafs under the node

search by "id", "name", "alias"

### Species (leaf)

```
{
    "id": "unique text",
    "name": "text",
    "alias": "optional text"
}
```
`name` - Latin name, `alias` - English name