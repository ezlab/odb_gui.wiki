Files data is an array of file records - 

```
{
   "name": text,
   "size": number,
   "date": text,      // date of upload in ISO 8601
   "filefmt": text,   // "FASTA" | "UNDECIDED"
   "status": text,    // "ok_fasta" | "warn_fasta"
   "analysis": array, // array of analysis records
   "countdown": text
}
```

Analysis record -

```
{
   "id": text,      // analysis ID
   "level": text,   // clade ID
   "date": text,    // analysis date in ISO 8601
   "state": text
}
```

