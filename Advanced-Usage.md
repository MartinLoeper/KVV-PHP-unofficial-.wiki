## Search
The [Basic Usage Section](https://github.com/MartinLoeper/KVV-PHP-unofficial-/wiki/Basic-Usage) already explained some simple operations, you can do with the KVV API. Now, you are ready to get an enhanced insight into what is actually possible with the full power of this API, if you want to build complex applications.

### Search Optimization
The search method is able to process a bunch of parameters:
```php
search($origin, $destination, $timestamp, $travel_type='dep', $no_solid_stairs=FALSE, $no_escalators=FALSE, $no_elevators=FALSE, $low_platform_vehicle=FALSE, $wheelchair=FALSE, $change_speed='normal', $lang='');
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