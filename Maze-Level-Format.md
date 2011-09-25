We need to decide the format of our mazes to be saved by the webapp and loaded on the handset. Important considerations are what formats are easy to use on Android, and which formats will be easy to extend with new features.

## Json format
<code><pre>
[{ "id" : \<int>,
   "user_added" : \<bool>,
   "lat" : \<int>,
   "lng" : \<int>,
   "neighbors" : [\<int>]}+]
}]
</code></pre>