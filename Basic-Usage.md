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

Heads Up! You don't have to type the full namespace of the basic KVV module when you write the following: `use \KVV\EFA;`. 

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

Heads Up! There are getter methods provided for all attributes. So if you want to get the name of the first location suggestion, you have to call:
```php
$suggestions[0]->getName()
```
This method delivers up to 20 suggestions at once. If no matching objects are found, it will often return either an empty array or an array containing nothing but a location object with to name that was not found.

#### Search
The search method is used to search for a route between two different locations.

```php
$efa = new \KVV\EFA();
$tripRequest = $efa->search('Karlsruhe Hbf', 'Karlsruhe KIT Campus Süd', time());
```

As you see, the result is wrapped into a TripRequest-Object. This is necessary, because the KVV server does only respond with some usable Trip-Objects if the provided station names are not ambivalent.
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
In this case the KVV server will respond that something is missing using the given station names. You have to provide a very precise station name! The server helps you to accomplish that, sending some suggestions which location you may have in mind. To get this TripLocationSuggestion-Object, use the <kbd>getInfo()</kbd> method of the _TripRequest_ object.

```php
[...]
$suggestionObj = $tripRequest->getInfo();
$destinations = $suggestionObj->getDestinationSuggestions();
$origins = $suggestionObj->getOriginSuggestions();
```

The methods <kbd>getDestinationSuggestions()</kbd> and <kbd>getOriginSuggestions()</kbd> return an array of strings with an accurate name for you to use.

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

In this case you have to specify which station to use. You can do this using the <kbd>utilize()</kbd> method of the TripLocationSuggestion-Object:

```php
$suggestionObj->utilize(0, 0);
```

The first parameter is the index of the _$origins_ array and the second parameter is the index of the _$destinations_ array which you want to select. In fact, the <kbd>utilize(0, 0)</kbd> call above internally invokes the <kbd>search()</kbd> method again with 'Karlsruhe, Hauptbahnhof' as origin parameter and 'Karlsruhe, KIT Campus-Süd / Universität Karlsruhe (TH)' as destination parameter.

The <kbd>utilize()</kbd> method just as the <kbd>search()</kbd> method, returns an object of type \KVV\Type\TripRequest, which then provides access to a valid Trip-Object, using the <kbd>getInfo()</kbd> method.

Heads Up! If you don't want to care about the complaints by the KVV server, you can advise the library to automatically take the most accurate suggestions, using the <kbd>getFirstMatch()</kbd> method:

```php
$efa = new \KVV\EFA();
$trips = $efa->search('Karlsruhe Hbf', 'Karlsruhe KIT Campus Süd', time())->getFirstMatch()->getInfo();
```

In this case an array of possible trips is directly returned and saved to _$trips_. The array holds objects of type _\KVV\Type\Trip_. Which information is available and the names of the respective getters, can be looked up in the [Types](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Types) section.

**Caution!** There is one type of exception which is thrown by the <kbd>search()</kbd> method, you should always catch! The `\KVV\RouteNotFoundException` is thrown if the KVV server could not find any route between the provided locations.

<blockquote>
You also should consider catching \GuzzleHttp\Exception\TransferException on every API call, because those kinds of exceptions might happen for various reasons during HTTP requests.
</blockquote>

This page only provides some basic examples for a better understanding of the API. For further reading, please use the [Advanced Usage Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Advanced-Usage).

### Examples
Now some full examples of common tasks.

**1.) Get departure time of next public transport from 'Karlsruhe, Hauptbahnhof' to 'Karlsruhe, Durlacher Tor'**

```php
try {
	$efa = new \KVV\EFA();
	$trips = $efa->search('Karlsruhe Hauptbahnhof', 'Karlsruhe Durlacher Tor', time())->getFirstMatch()->getInfo();
	$most_recent_trip = $trips[0];
	$departure_time = $most_recent_trip->getInterval()[0];
	$arrival_time = $most_recent_trip->getInterval()[1];
        echo 'Next transport departs '.date("G:i", $departure_time ).' and arrives '.date("G:i", $arrival_time);
}
catch(\KVV\RouteNotFoundException $e) {
	echo "\n\nNo route found!\n\n";
}
```


***


**2.) Instruct the user to make a more precise input**

```php
try {
	$efa = new \KVV\EFA();
	$tripRequest = $efa->search('Karlsruhe Hauptbahnhof', 'Karlsruhe Durlach', time());
    if($tripRequest->isCompleted()) {
		// do the work
	}
	else {
		$suggestionObj = $tripRequest->getInfo();
		echo "<pre>Your selection was not precise enough. Choose between one of the following options:\n\nOrigin:\n";
	        foreach($suggestionObj->getOriginSuggestions() AS $index=>$origin) {
			echo ($index+1).".) ".$origin."\n";
		}
		echo "\n\nDestination:\n";
			
		foreach($suggestionObj->getDestinationSuggestions() AS $index=>$destination) {
			echo ($index+1).".) ".$destination."\n";
		}
			
		echo '</pre>';
	}
}
catch(\KVV\RouteNotFoundException $e) {
	echo "\n\nNo route found!\n\n";
}
```

As you can see, the destination 'Karlsruhe Durlach' is not unique, because it is the name of the region and a part of some station names!
In this example, you have to provide some hyperlink or form, which sends the user selection back to the server to process the request with a fresh call to <kbd>search()</kbd>. For an example of that workflow, you can visit the [KVV EFA (English)](http://info.kvv.de/index.php?id=1042&no_cache=1&L=1).