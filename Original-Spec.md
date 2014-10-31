# odb gui specs


## header

header (load static html): UniGe/SIB logo/links; ezlab header with links


## home page

static home page with intro, 2-line demo w examples, prog. API, citations(first/last), data/soft links

## footer

disclaimer, license, funding, donate?, help request


## right-side window "search panel" (sidebar)

from top:

### a. keyword text query form

to be submitted to backend 'as is' on enter click

### b. phyloprofiles drop-down menu

to be submitted to backend as is OR custom profiles of selected species/clades

> allow a. AND b. input at the same time

### //c. sequence search multiline text input OR file upload

(JS check of max file size & type (txt/zip/gz)) (sets a.&b. to null if used)

### d. "selected orthology-level, and species" panel 

- (shows selection from the e.&f.; enable removal)
- user_cookie_selected/default_selected 
- [? how difficult it would be to show it as trimmed tree from f.]
  * fully openned by default
  * optional (if b. custom profiles selected) profile-specification [instead of the fancytree's "icon"-placeholder]
  * show all parent nodes till root
  * only one check-box (with the clade_id) can be selected (the lowest common by default OR user-checked)

> fully client-side JS controlled from f.	
	

### e. text input field to search the tree nodes in f.

finds, opens the tree till the node, selects it, and add it to d. 

- expanding with ending '*' by default
- searching by taxId (check-box id), english, and latin names (in this order; would be great to propose auto-completion after 4+ letters typed)
- splits on ',' as independent searches
- only on the client side in JS 


### f. JS rendering of the taxonomy tree

received as json from the backend (re fancytree demo)

- format: check_box (json 'id'), i/latin_name/ ('latin') [common_name ('english') for leaves], :'count' (for inner-nodes; 'on-demand' dynamic loading if >cut_off e.g. 500)
- does it support ordering, open/closed state e.g. from user cookies? or can only be done at the backend?
- one-click on the text_name opens/closes inner-nodes, selects/unselects leaves
- 2 types of inner-node 'selected' images: 1 - "node selected" as fully coloured box (red), and 2 - "some children selected" as half by diagonal coloured box (green as is)
- double-click on the text_name selects/unselcts inner-nodes and all children (m.b. disallow selection of nodes with >cut_off e.g. 50 with a popup message)
- one-click on selection box selects/unselcts it 
- if some nodes selected then parent node marked as 'half-selcted'
- by default, the lowest parent node of any selections is "selected", but user is allowed to select any (one only, as radio-button) higher parents
  * [? would be great if: double-click on leave's organism name 'yellow-highlight' this text on the tree and this organism in the gene table of the result page]
  * [? no line wrapping for node names]
- when something is selected/unselected updates d. [and, if speed allows, re-submits the query to update the results panel: if the parent node selection is the same just adds the selected organisms to the genes table]


## left-side window "results panel" 

simplify the structure of nested tables as much as possible (should be nice looking, not necessarily as it is now)

* a. header box: Odb_logo.version (left-aligned, home-linked), context/user specific Help & History (right-aligned as now)
* b. user query (level, text_search, profile etc), and number of returned results (OGs)
* c. paging if >5 results, by 5 per page (as it is now)
* d. for each group record:
  OG-level descriptors, i.e. 
  - left aligned: ID (not null, linked to self-query that can be copied as http://...), text name if not null styled as header; right-aligned: links to 'Fasta', 'Tab delimited', 'print' etc [executed on demand(click)]
  - 'Functional Category' (if not null; header of the section followed by possibly a few lines of text provided by backend)
  - 'Gene Ontology' (if not null; header of the section followed by possibly a few lines of text provided by backend)
  - 'InterPro domains' (if not null; header of the section followed by possibly a few lines of text provided by backend)
  - phenotype data (only a small subset of genes in a handfull of organisms; e.g. like organism:xx_data_xx)
				[? can it be shown as a tree from f.]
  - 'Evolutionary rate' ("the colored bin bar" from a real number, min/max defined)
  - 'Phyletic Profile', re xx genes in yy species etc 
  - 'Gene Architecture'
* e. Table of constituting genes and their descriptors for each OG:
  - organism one after another _in the shown tree order_ (taxId served, shows abbreviation from the latin_name on the tree, link refocus to the tree in f.)
  - emunerated genes for each organism:
    * id of the gene (html-linked)
    * (UniProt id html-linked if not null)
    * synonims & phenotype popups 
    * description ('yellow-highlight' the query keyword if defined)
    * length (decorated if outside std.), exon-count, InterPro domains (as served by backend; linked to self-query)
> only for organisms selected by tree [additional organisms are added on demand(change of selection on the tree)]
 - "all organisms/genes" for this OG (at this level) exapdable box by demand  
		