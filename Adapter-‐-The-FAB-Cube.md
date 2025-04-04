# The FAB Cube
The FAB Cube is a repository that stores an up-to-date list of all Flesh and blood cards. To start using this adapter, you will need to download `card.json` from their [Git repo](https://github.com/the-fab-cube/flesh-and-blood-cards/tree/develop/json).

Here's the link to the raw JSON for English printed cards.
```
https://raw.githubusercontent.com/the-fab-cube/flesh-and-blood-cards/refs/heads/develop/json/english/card.json
```

To get started, firstly you will need to create a new adapter and point it to the JSON file.
```php
use Memuya\Fab\Adapters\TheFabCube\TheFabCubeAdapter;

$adapter = new TheFabCubeAdapter('/path/to/card.json');
```

# Single Card
To retrieve a single card by name, you can use the `getCard()` method.
```php
/** @var \Memuya\Fab\Adapters\TheFabCube\Entities\Card $card */
$card = $adapter->getCard('Luminaris');
```

# Card List
To retrieve a list of cards, you can use the `getCards()` method. When you pass no filters to this method it will return all cards stored in the JSON file.
```php
/** @var array<\Memuya\Fab\Adapters\TheFabCube\Entities\Card> $cards */
$cards = $adapter->getCards();
```

# Filtering
Filters are used to tell the adapter how we want to filter down the list of cards. Out of the box, a bunch of filters have already been created and registered for you by default.

All filters are under the `\Memuya\Fab\Adapters\TheFabCube\Filters\` namespace and correspond to a property marked as `#[Parameter]` in `\Memuya\Fab\Adapters\TheFabCube\SearchCriteria\Cards\CardsSearchCriteria`.

<details>
<summary>Filters List</summary>

| Filter                                   |
|------------------------------------------|
| AbilitiesAndEffectsFilter                |
| AbilitiesAndEffectsKeywordsFilter        |
| ArcaneFilter                             |
| BlitzBannedFilter                        |
| BlitzLegalFilter                         |
| BlitzLivingLegendFilter                  |
| BlitzSuspendedFilter                     |
| CardKeywordsFilter                       |
| CcBannedFilter                           |
| CcLegalFilter                            |
| CcLivingLegendFilter                     |
| CcSuspendedFilter                        |
| CommonerBannedFilter                     |
| CommonerLegalFilter                      |
| CommonerSuspendedFilter                  |
| CostFilter                               |
| DefenceFilter                            |
| FunctionalTextFilter                     |
| FunctionalTextPlainFilter                |
| GrantedKeywordsFilter                    |
| HealthFilter                             |
| IntelligenceFilter                       |
| InteractsWithKeywordsFilter              |
| LlBannedFilter                           |
| LlLegal                                  |
| LlRestrictedFilter                       |
| NameFilter                               |
| PitchFilter                              |
| PlayedHorizontallyFilter                 |
| PowerFilter                              |
| RemovedKeywordsFilter                    |
| SetNumberFilter                          |
| TypeFilter                               |
| TypeTextFilter                           |
| UniqueIdFilter                           |
| UpfBannedFilter                          |
</details>

```php
// Get all cards that:
// - Cost 1 to play.
// - Pitch for 1.
// - Have an attack power of 3.
$cards = $adapter->getCards([
    'cost' => '2',
    'pitch' => new \Memuya\Fab\Utilities\CompareWithOperator(Pitch::Three),
    'power' => '3',
]);
```

To add custom filters, please see the [Adapter - File](https://github.com/Memuya/fabdb-php-sdk/wiki/Adapter-%E2%80%90-File) wiki page.

You can access the `FileAdapter` object via the getter:
```php
/** @var \Memuya\Fab\Adapters\File\FileAdapter $fileAdapter */
$fileAdapter = $adapter->getFileAdapter();
```