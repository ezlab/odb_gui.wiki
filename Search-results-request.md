The search request returns [[Search results data]] using standard [[Results envelope]] with `count` attribute (pagination).

Service URL: `/data/search`

Method: GET

Parameters:
- `keywords` - text
- `phyloprofile` - text
- `level` - clade ID
- `species` - comma-separated list of clade/species IDs
- `skip` - items to skip (pagination, default 0)
- `limit` - max items to send (pagination, default 100)

