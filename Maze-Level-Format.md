We need to decide the format of our mazes to be saved by the webapp and loaded on the handset. Important considerations are what formats are easy to use on Android, and which formats will be easy to extend with new features.

## Existing XML parsers
* ...

## Other potential file formats
* ...

## Example usage
I'm guessing that if we go with XML, we'll have a form of something similar to (feel free to edit):
```xml
<node id="42">
  <latitude>136.98239</lattitude>
  <longitude>-96.1234</lattitude>
</node>
<node id="27">
  <latitude>136.98843</lattitude>
  <longitude>-96.12282</lattitude>
</node>
<edge id="13">
  <link node="27"/>
  <link node="42"/>
</edge>
```