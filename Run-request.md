The run request triggers analysis calculation of the selected file.

Service URL: `/run`

Method: POST

Parameters (map):
- `anatype` - analysis type ('map')
- `file` - file name
- `name` - species name
- `placeAt` - clade id
- `mapTo` - clade id
- `species` - species id list (comma-separated)


Parameters (busco):
- `anatype` - analysis type ('busco')
- `file` - file name
- `name` - run name
- `clade` - BUSCO clade (text)


