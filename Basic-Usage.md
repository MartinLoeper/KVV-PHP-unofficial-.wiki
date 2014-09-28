### Setup
Remember to include all library files using composer's autoloader:

`require_once("vendor/autoload.php");`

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
The main target of this (basic) endpoint is the search for routes between two destinations and retrieval of tram station names.
For that purpose the EFA object provides two methods: **search** and **autocomplete**.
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