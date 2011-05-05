We need to decide the format of our mazes to be saved by the webapp and loaded on the handset. Important considerations are what formats are easy to use on Android, and which formats will be easy to extend with new features.

## Existing XML parsers
* ...

## Other potential file formats
* ...

## Example usage
Json format:

{"node" : [{ "id" : <int>,
             "lat" : <int>,
             "lng" : <int>,
             "neighbors" : [<int>]}+],
 "routes" : { "id1 id2" : [{"lat" : <int>, "lng" : <int>}]}

For a graph, all we need are nodes and edges. This XML format describes the following data structures in python:

class Node:
  def __init__(self, latlng):
    self.latlng = latlng

class Edge:
  """
  s and e are both of type Node.
  """
  def __init__(self, s, e):
     self.s = s
     self.e = e

```