initial page: /
- shows intro text on the left
- tree state reloaded from saved state (cookies etc.)

content pages: /?page={{filename}}
- for static content, like disclaimer page
- page: filename, without extension, relative to /ui/pages folder

search results: /?keywords={{text}}&phyloprofile={{text}}&level={{id}}&species={{id1,id2,..}}
- internal data request for the search results uses the same params, plus pagination
- keywords: 'Search by' textbox
- phyloprofile: 'Phyloprofile' dropdown box
- level: calculation level from the second drop down (clade id)
- species: list of species/clades ids
