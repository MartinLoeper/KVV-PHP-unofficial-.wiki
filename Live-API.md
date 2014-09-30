### Description
The Live API is a module to request realtime data from the tram stops in Karlsruhe.
It is limited to most of the tram stops, so bus stops cannot be requested.
That means that you always have to catch `\KVV\Live\NoLiveDataAccessException` for the case that the requested stop id is invalid or just no live data access is provided!

### Setup
Remember to include all library files using composer's autoloader:

```php
require_once("vendor/autoload.php");
```

### Live KVV-API
EFA is the german abbreviation for 'electronic timetable information'.
The Live API uses a public unofficial API endpoint from [KVV Webapp](http://live.kvv.de/) which provides structured data in JSON format. This significantly increases the speed in comparison to the basic `\KVV\EFA` API.

<blockquote>
<b>Caution!</b> The Live API in contrast to the basic API resides in the <code>KVV\<b>Live</b>\EFA</code> namespace.
</blockquote>

In the following the usage of the live API will be demonstrated with some examples.

### Search stop by name
This functionality is similar to the <kbd>autocomplete()</kbd> method of `\KVV\EFA`.
It differs in the return type, because `\KVV\Live\EFA` provides a <kbd>search()</kbd> method which returns an array with objects of type `KVV\Type\Stop`. `KVV\Type\Stop` holds some additional data like latitude and longitude.

```php
$efa = new \KVV\Live\EFA();
var_dump($efa->search('Karlsruhe Durlach'));
```

The var_dump above returns the following:
```php
array (size=20)
  0 => 
    object(KVV\Type\Stop)[17]
      private 'id' => string 'de:8212:3' (length=9)
      private 'name' => string 'Karlsruhe Durlacher Tor' (length=23)
      private 'lat' => float 49.00895182
      private 'lon' => float 8.41818042
[...]
```

<blockquote>
The getters of objects from `\KVV\Type` namespace can be looked up using the <a href='https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Types'>Types Section</a>.
</blockquote>

### Search stop by id
If you already have a stop id, you can request the rest of the data this way.
The <kbd>searchById()</kbd> method always returns an objects of type \KVV\Type\Stop.

```php
$efa = new \KVV\Live\EFA();
try {
	var_dump($efa->searchById('de:8212:3'));
}
catch(\KVV\Live\NoLiveDataAccessException $e) {
	echo "Invalid stop id or no live data access!";
}
```

<b>Output:</b>
```php
object(KVV\Type\Stop)[17]
  private 'id' => string 'de:8212:3' (length=9)
  private 'name' => string 'Karlsruhe Durlacher Tor' (length=23)
  private 'lat' => float 49.00895182
  private 'lon' => float 8.41818042
[...]
```

### Search stop by latitude/longitude
If you have a latitude/longitude pair, you can search for the next stop.
The <kbd>searchByLatLon()</kbd> method will return an object of type `\KVV\Type\StopExt` which extends `\KVV\Type\Stop`, adding the distance property.

```php
$efa = new \KVV\Live\EFA();
try {
	var_dump($efa->searchByLatLon(49.00895182, 8.41818042));
}
catch(\KVV\Live\NoLiveDataAccessException $e) {
	echo "Invalid stop id or no live data access!";
}
```

<b>Output:</b>

```php
array (size=10)
  0 => 
    object(KVV\Type\StopExt)[17]
      private 'distance' => int 0
      private 'id' (KVV\Type\Stop) => string 'de:8212:3' (length=9)
      private 'name' (KVV\Type\Stop) => string 'Karlsruhe Durlacher Tor' (length=23)
      private 'lat' (KVV\Type\Stop) => float 49.00895182
      private 'lon' (KVV\Type\Stop) => float 8.41818042
[...]
```

### Grab live departures by stop id
If you know the name of the stop, you nevertheless have to call <kbd>search()</kbd> to obtain the stop id, which then can be used along with <kbd>getDepartures()</kbd>. The method returns an array with objects of type `\KVV\Type\Departure`.

```php
$efa = new \KVV\Live\EFA();
try {
	$stop_id = $efa->search('Karlsruhe Hbf Vorplatz')[0]->getId();	// get id of the first search result (similar to getFirstMatch() in \KVV\EFA)
	var_dump($efa->getDepartures($stop_id));
}
catch(\KVV\Live\NoLiveDataAccessException $e) {
	echo "Invalid stop id or no live data access!";
}
```

<b>Output:</b>

```php
array (size=10)
  0 => 
    object(KVV\Type\Departure)[39]
      private 'route' => string '4' (length=1)
      private 'destination' => string 'Tivoli' (length=6)
      private 'direction' => int 1
      private 'lowfloor' => boolean true
      private 'realtime' => boolean true
      private 'stopPosition' => int 2
      private 'time' => string '0' (length=1)
      private 'timestamp' => int 1412026323
      private 'traction' => int 0
[...]
```

<blockquote>
<b>Caution!</b>
Do not forget to catch the Exception of Type <code>\KVV\Live\NoLiveDataAccessException</code> which is thrown if an invalid stop id is passed or the given stop has no live data access.
</blockquote>

<blockquote>
As you can see, we use the first element returned by $efa->search('Karlsruhe Hbf Vorplatz') by using the array access operator [0]. This is not best practice here, because the KVV server does not return the suggestions as accurate as required in most cases. For more information how to do a correct match read the <a href="https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Live-API#automatically-use-the-first-suggestion">Automatically use the first suggestion</a>.
</blockquote>

### Grab live departures by stop id and route
If you want to get live departures from a specific stop for a specific route, you have to use the <kbd>getDeparturesByRoute()</kbd> method which is very similar to <kbd>getDepartures()</kbd>. It returns an array with objects of type `\KVV\Type\Departure`.

```php
$efa = new \KVV\Live\EFA();
try {
	$stop_id = $efa->search('Karlsruhe Hbf Vorplatz')[0]->getId();	// get id of the first search result (similar to getFirstMatch() in \KVV\EFA)
	var_dump($efa->getDeparturesByRoute($stop_id, '47'));
}
catch(\KVV\Live\NoLiveDataAccessException $e) {
	echo "Invalid stop id or no live data access!";
}
```

<b>Output:</b>

```php
array (size=2)
  0 => 
    object(KVV\Type\Departure)[39]
      private 'route' => string '47' (length=2)
      private 'destination' => string 'Stupferich' (length=10)
      private 'direction' => int 2
      private 'lowfloor' => boolean true
      private 'realtime' => boolean true
      private 'stopPosition' => int 7
      private 'time' => string '23:53' (length=5)
      private 'timestamp' => int 1412027580
      private 'traction' => int 0
[...]
```

### Check if stop belongs to route
If you want to know if a stop is part of a route, the best way is to use the <kbd>isStopPartOfRoute()</kbd> method.

```php
$efa = new \KVV\Live\EFA();
$stop_id = $efa->search('Karlsruhe Hbf Vorplatz')[0]->getId();	// get id of the first search result (similar to getFirstMatch() in \KVV\EFA)
var_dump($efa->isStopPartOfRoute($stop_id, '47'));  // true if stop 'Karlsruhe Hbf Vorplatz' is part of route 47, otherwise false
```

In this case you do not have to catch the `\KVV\Live\RouteNotFoundException` because the <kbd>isStopPartOfRoute()</kbd> method handles that internally for you.

<blockquote>
Again, we use the first element returned by $efa->search('Karlsruhe Hbf Vorplatz') by using the array access operator [0]. This is not best practice here, because the KVV server does not return the suggestions as accurate as required in most cases. For more information how to do a correct match read the <a href="https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Live-API#automatically-use-the-first-suggestion">Automatically use the first suggestion</a>.
</blockquote>

### Automatically use the first suggestion
If you do not care if there are similar stop names, just use the built in helper function <kbd>\KVV\Live\EFA::getMostProbableMatch()</kbd>.

```php
$efa = new \KVV\Live\EFA();
try {
	$query = 'Hochstetten';  // the searchphrase
	$stops = $efa->search($query);  // returns an array with possible stops
	$stop = \KVV\Live\EFA::getMostProbableMatch($stops, $query);  // auto select the most probable one
	var_dump($efa->getDepartures($stop->getId()));  // get departures from this auto selected stop
}
catch(\KVV\Live\NoLiveDataAccessException $e) {
	echo "Invalid stop id or no live data access!";
}
```

For more useful examples, visit the [Examples Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Examples#kvv-live-api).