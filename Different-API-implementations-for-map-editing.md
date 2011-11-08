## Points/edges API

### POINTS
`CREATE {lat, long}` returns `id`

`GET {id}` returns `(lat,long)`

### EDGES
`CREATE {pointId1, pointId2}` returns `id`

`GET {edgeId}` returns `(pointId1, pointId2)`

`GET {pointId}` returns `set({edgeId})`

## Edges-only API
`CREATE {lat1, long1, lat2, long2}` returns `id`

`GET {id}` returns `{lat1, long1, lat2, long2}`

`GET {lat1,lat2}` returns `set({edgeId})`