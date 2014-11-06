The species tree request returns [species tree data](https://github.com/ezlab/odb_gui/wiki/Species-tree-data) using standard [results envelope](https://github.com/ezlab/odb_gui/wiki/Results-envelope).

Service URL: `/data/tree`

Parameters (initial implementation):
- none

Parameters (on-demand sub-tree loading):
- `id` - parent node id, empty for the top-level nodes