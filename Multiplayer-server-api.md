# API
The API response from the server tells the location of all the other players, and also whether the requesting player is dead or not. It should include at least the following information:

<pre>
{
 'players' : [
    { 'pid' : int, 'lat' : float, 'lng' : float, 'DARREN?' : bool }
  ],
 'dead' : bool
}
</pre>