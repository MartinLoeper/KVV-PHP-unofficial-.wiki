## Search
The [Basic Usage Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Basic-Usage) already explained some simple operations, you can do with the KVV API. Now, you are ready to get an enhanced insight into what is actually possible with the full power of this API, if you want to build complex applications.

### Search Optimization
The search method is able to process a bunch of parameters:
```php
search($origin, $destination, $timestamp, $travel_type=EFA::TRAVEL_TYPE_DEPARTURE, $no_solid_stairs=FALSE, $no_escalators=FALSE, $no_elevators=FALSE, $low_platform_vehicle=FALSE, $wheelchair=FALSE, $change_speed=EFA::TRAVEL_CHANGE_SPEED_NORMAL, $lang=EFA::LANGUAGE_GERMAN)
```
As you can see, only the first three parameters are mandatory.
* _$origin_ and _$destination_ have to provide a string with the name of the location.
* _$timestamp_ expects an UNIX timestamp.
* _$travel_type_ specifies if the given timestamp should be the arrival time ('arr') or departure time ('dep'). It is recommended to use the EFA class constant to set this parameter: `\KVV\EFA::TRAVEL_TYPE_DEPARTURE` or `\KVV\EFA::TRAVEL_TYPE_ARRIVAL`.
* If _$no_solid_stairs_ is set TRUE, no fixed stairs will be used.
* If _$no_escalators_ is set TRUE, no escalators will be used.
* If _$no_elevators_ is set TRUE, no lifts will be used.
* If _$low_platform_vehicle_ is set TRUE, the system only returns trips with low-floor vehicles.
* If _$wheelchair_ is set TRUE, vehicles with wheelchair lift or level entrances will be requested.
* _$change_speed_ is the walking time the user needs. It will be used to calculate the walking time between two stations (especially if changes are needed). It is recommended to use the EFA class constant to set this parameter: `\KVV\EFA::TRAVEL_CHANGE_SPEED_SLOW`, `\KVV\EFA::TRAVEL_CHANGE_SPEED_MEDIUM`, `\KVV\EFA::TRAVEL_CHANGE_SPEED_FAST`.
* _$lang_ is the language which should be used for some labels. It is recommended to use the EFA class constant to set this parameter: `\KVV\EFA::LANGUAGE_GERMAN`, `\KVV\EFA::LANGUAGE_ENGLISH`, `\KVV\EFA::LANGUAGE_FRENCH`, `\KVV\EFA::LANGUAGE_ITALIAN`, `\KVV\EFA::LANGUAGE_TURKISH`.

With the additional parameters above, you are hopefully able to optimize your search.

### Paging (discouraged)
The API provides some simple methods to get previous and next trips. This system is accomplished using sessions on the KVV server-side. The API manages a session id for you.

<blockquote>
Caution! The usage of this paging mechanism is discouraged, because the server will return all trips with every request. So the processing time rises on a linear basis with every call to <kbd>getNext()</kbd> or <kbd>getPrevious()</kbd>. It is recommended to make a fresh call to search() with an updated $timestamp instead.
</blockquote>

Some examples adressing the new paging mechanism you can find in the section [Paging (recommended implementation)](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Advanced-Usage#paging-recommended-implementation).

```php
$efa = new \KVV\EFA();
$trips = $efa->search('Karlsruhe Hbf', 'Karlsruhe Durlacher Tor', time())->getFirstMatch()->getInfo();
// now you can work with the trip request and display the routes
$previous_trips = &$trips[0]->getPrevious();
// now you have the routes that depart directly before those in $trips
```

As you can see the _getPrevious()_ and _getNext()_ methods are provided by the _\KVV\Type\Trip_-Object.
The following is an example, how you can enable a user to use this mechanism. For this purpose, you have to transmit the state of the EFA object between server and client. You can do this, using the <kbd>serialize()</kbd> method of the _\KVV\EFA_-Object.

```php
/* Used to output the departure time */
$func = function($trips) {
	echo '<pre>';
	foreach($trips AS &$trip) {
		echo date('G:i', $trip->getInterval()[0])."\n";
	}
	echo '</pre>';
};
	
if(isset($_GET['action'])) {
	switch($_GET['action']) {
		case "next":
			$efa = \KVV\EFA::populate($_GET);
			$trips = &$efa->getPrevious(FALSE);
			$func($trips);
		break;
		case "prev":
			$efa = \KVV\EFA::populate($_GET);
			$trips = &$efa->getPrevious();
			$func($trips);
		break;
	}
}
else {
	$efa = new \KVV\EFA();
	$trips = $efa->search('Karlsruhe Hbf', 'Karlsruhe Durlacher Tor', time(), \KVV\EFA::TRAVEL_TYPE_DEPARTURE)->getFirstMatch()->getInfo();
	$func($trips);
}

/* HERE THE TRANSMISSION HAPPENS */
echo "\n\n<a href='?".$efa->serialize()."&action=next'>next</a>\n\n";
echo "\n\n<a href='?".$efa->serialize()."&action=prev'>prev</a>\n\n";
```

### Paging (recommended implementation)
The following implementation is significantly faster than the basic one above.
It uses the given `\KKV\Type\Trip`-Objects to build a suitable search request, so it is not based on the KVV 'tripScroll' endpoint.
The `\KVV\Type\TripRequest` provides the <kbd>getPrevious()</kbd> and <kbd>getNext()</kbd> methods that both return an array with objects of type `\KVV\Type\TripRequest`.

```php
$efa = new \KVV\EFA();
$trip_request = $efa->search('Karlsruhe Hauptbahnhof', 'Karlsruhe Durlacher Tor', time())->getFirstMatch();  // obtain a \KVV\Type\TripRequest object
$trips = $trip_request->getInfo(); // here we have the requested trips...
$next_trips = $trip_request->getNext()->getInfo(); // ...and here we have the trips following those in $trips
$previous_trips = $trip_request->getPrevious()->getInfo(); // ...and here we have the trips preceding those in $trips
```

The <kbd>getNext()</kbd> and <kbd>getPrevious</kbd> methods of `\KVV\Type\TripRequest` both take parameters similar to <kbd>search()</kbd> in `\KVV\EFA`.

```php
getNext($no_solid_stairs=FALSE, $no_escalators=FALSE, $no_elevators=FALSE, $low_platform_vehicle=FALSE, $wheelchair=FALSE, $change_speed=\KVV\EFA::TRAVEL_CHANGE_SPEED_NORMAL);
getPrevious($no_solid_stairs=FALSE, $no_escalators=FALSE, $no_elevators=FALSE, $low_platform_vehicle=FALSE, $wheelchair=FALSE, $change_speed=\KVV\EFA::TRAVEL_CHANGE_SPEED_NORMAL);
```

You do not have to override any of those parameters, because they are all optional. Nevertheless remember that you **have to** set them, if you set any of them in <kbd>search()</kbd>, because they are not passed automatically.