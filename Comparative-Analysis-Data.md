The data request returns standard [[Results envelope]] with two elements -

* data - array of species data
* legend - human-readable fraction labels to create chart legend

```
data: [species1, species2, species3, ...],
legend: [...]
```

Each species record has a name attribute and an array of fraction values

```
{
    name: text, // Species name to be used as chart label
    fractions: [number, number ...]
}
```

The fraction values are aggregate, i.e. the last fraction gives total number of genes, not the difference with the previous one.


The fractions names are provided in a legend array (in the same order as fraction values) -

```
[text, text ...]
```

