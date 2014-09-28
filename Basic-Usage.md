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
