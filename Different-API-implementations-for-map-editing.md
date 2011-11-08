## Points/edges API

### POINTS
`CREATE {lat, long}` returns `id`

`GET {id}` returns `(lat,long)`

### EDGES
`CREATE {pointId1, pointId2}` returns `id`

`GET {edgeId}` returns `(pointId1, pointId2)`

`GET {pointId}` returns `set({edgeId})`

## Edges-only API