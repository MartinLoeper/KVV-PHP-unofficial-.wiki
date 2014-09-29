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