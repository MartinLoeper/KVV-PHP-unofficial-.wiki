### Setup
Remember to include all library files using composer's autoloader:

```php
require_once("vendor/autoload.php");
```

### Basic KVV-API
EFA is the german abbreviation for 'electronic timetable information'.

Create a new EFA-Object:

```php
$efa = new \KVV\EFA();
```

An EFA-Object manages sessions and handles internal data when HTML code is parsed.
It parses the [KVV-Info endpoint](http://info.kvv.de/) which really is an experimental operation and thus may fail in the future if the KVV changes the look of their webpage.

You don't have to type the full namespace of the basic KVV module when you write the following: `use \KVV\EFA;`. 

In this case your code would look like the following:

```php
use \KVV\EFA;

$efa = new EFA();
```

### Operations
The main target of this (basic) endpoint is the search for routes between two locations and retrieval of tram station names (autocomplete).
For that purpose the EFA object provides two methods: <kbd>search()</kbd> and <kbd>autocomplete()</kbd>.
#### Autocomplete
The autocomplete method is used to search for the name of a station, famous location or a street.
It returns an array which contains objects of type _\KVV\Type\location_.

```php
	$efa = new \KVV\EFA();
	$suggestions = $efa->autocomplete('Karlsruhe Durlach');
	var_dump($suggestions);
```

Here is a snippet of the exemplary var_dump above.

```php
array (size=20)
  0 => 
    object(KVV\Type\Location)[17]
      private 'name' => string 'Karlsruhe, Karlsruhe-Durlach' (length=28)
      private 'type' => string 'stop' (length=4)
 [...]
```

There are getter methods provided for all attributes. So if you want to get the name of the first suggested location, you have to call:
```php
[...]
$suggestions[0]->getName()
```
The other attribute available in the `\KVV\Type\Location` is the type. With the following getter you can request this type attribute:
```php
[...]
$suggestions[0]->getType()
```
The <kbd>getType()</kbd> method of the `\KVV\Type\Location` object returns either 'stop', 'loc' or 'poi', also available as class constants `\KVV\Type\Location::TYPE_STOP`, `\KVV\Type\Location::TYPE_LOCATION`, `\KVV\Type\Location::TYPE_POINT`. You can find more information about those types in the [Types Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Types).

This method delivers up to 20 suggestions at once. If no matching objects are found, it will often return either an empty array or an array containing nothing but a location object with to name that was not found.

#### Search
The search method is used to search for a route between two different locations.

```php
$efa = new \KVV\EFA();
$tripRequest = $efa->search('Karlsruhe Hbf', 'Karlsruhe KIT Campus Süd', time());
```

As you see, the result is wrapped into a `\KVV\Type\TripRequest` object. This is necessary, because the KVV server does only respond with some usable `\KVV\Type\Trip` objects if the provided station names are not ambivalent.
So the user has to check if no further selection is needed before processing the response:

```php
$efa = new \KVV\EFA();
$tripRequest = $efa->search('Karlsruhe Hbf', 'Karlsruhe KIT Campus Süd', time());
if($tripRequest->isCompleted()) {
	// we can work with the data
}
else {
	// something is missing
	var_dump($tripRequest);
}
```

In the example above we try to find a route between two popular places: the main station in Karlsruhe ('Karlsruhe Hbf') and the south university campus of the KIT ('Karlsruhe KIT Campus Süd'). The third parameter expects an UNIX timestamp for the departure. (for more information about additional parameters visit the [Advanced Usage](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Advanced-Usage) section).
In this case the KVV server will respond that something is missing using the given station names. You have to provide a very precise station name! The server helps you to accomplish that, sending some suggestions which location you may have in mind. To get this `\KVV\Type\TripLocationSuggestion` object, use the <kbd>getInfo()</kbd> method of the _TripRequest_ object.

```php
[...]
$suggestionObj = $tripRequest->getInfo();
$destinations = $suggestionObj->getDestinationSuggestions();
$origins = $suggestionObj->getOriginSuggestions();
```

The methods <kbd>getDestinationSuggestions()</kbd> and <kbd>getOriginSuggestions()</kbd> return an array of arrays that contain a session identifier in first place and the human readable station name in second place.

You may wonder why this procedure is needed. Actually it is not really necessary, but the KVV service team wants to make sure, that the user does not accidently choose a wrong station, because they sometimes sound similar.
As you see in the example above, the user input for the origin station was fully matched with 'Karlsruhe, Hauptbahnhof', but for the destination, there are three similar stations available:

```php
 [...]
  private 'destination_stations' => 
    array (size=3)
      0 => string 'Karlsruhe, KIT Campus-Süd / Universität Karlsruhe (TH)' (length=56)
      1 => string 'Karlsruhe, KIT-Campus Nord Südtor' (length=34)
      2 => string 'Karlsruhe, Durlacher Tor / KIT-Campus Süd' (length=42)
 [...]
```

In this case you have to specify which station to use. You can do this using the <kbd>utilize()</kbd> method of the `\KVV\Type\TripLocationSuggestion` object:

```php
$suggestionObj->utilize(0, 0);
```

The first parameter is the index of the _$origins_ array and the second parameter is the index of the _$destinations_ array which you want to select. In fact, the <kbd>utilize(0, 0)</kbd> call above internally invokes the <kbd>search()</kbd> method again with 'Karlsruhe, Hauptbahnhof' as origin parameter and 'Karlsruhe, KIT Campus-Süd / Universität Karlsruhe (TH)' as destination parameter.

The <kbd>utilize()</kbd> method just as the <kbd>search()</kbd> method, returns an object of type `\KVV\Type\TripRequest`, which then provides access to a valid `\KVV\Type\Trip` object, using the <kbd>getInfo()</kbd> method.

If you don't want to care about the complaints by the KVV server, you can advise the library to automatically take the most accurate suggestions, using the <kbd>getFirstMatch()</kbd> or <kbd>getMostProbableMatch()</kbd> method:

```php
$efa = new \KVV\EFA();
$trips = $efa->search('Karlsruhe Hbf', 'Karlsruhe KIT Campus Süd', time())->getFirstMatch()->getInfo();
```

In this case an array of possible trips is directly returned and saved to _$trips_. The array holds objects of type _\KVV\Type\Trip_. Which information is available and the names of the respective getters, can be looked up in the [Types](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Types) section.

**Caution!** There is one type of exception which is thrown by the <kbd>search()</kbd> method, you should always catch! The `\KVV\RouteNotFoundException` is thrown if the KVV server could not find any route between the provided locations.

<blockquote>
You also should consider catching \GuzzleHttp\Exception\TransferException on every API call, because those kinds of exceptions might happen for various reasons during HTTP requests.
</blockquote>

This page only provides some basic examples for a better understanding of the API. For further reading, please use the [Advanced Usage Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Advanced-Usage). If you want to see some more useful examples, visit the [Example Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Examples#kvv-basic-api).