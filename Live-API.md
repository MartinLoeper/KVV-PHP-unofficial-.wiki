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
