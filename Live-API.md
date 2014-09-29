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
```