The data request returns standard [[Results envelope]] with two elements -

* data - array of species data
* legend - human-readable fraction labels to create chart legend

```
data: [species1, species2, species3, ...],
legend: {...}
```

Each species record has a name attribute and variable number of fraction attributes

```
{
    name: text, // Species name to be used as chart label
    f0: number,
    f1: number,
    f2: number,
    ...
    fn: number
}
```

The fractions names are provided in a legend element -

```
{
    f0: text,
    f1: text,
    ...
    fn: text
}
```

The fraction values are aggregate, i.e. the last fraction gives total number of genes, not the difference with the previous one.