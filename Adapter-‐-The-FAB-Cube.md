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

# Card List
To retrieve a list of cards, you can use the `getCards()` method. This library provides a `SearchCriteria` ready to go if you don't wish to create your own. If you pass no filters to `CardsSearchCriteria`, it will return all cards stored in the JSON file (i.e. no filters applied).
```php
/** @var array<\Memuya\Fab\Adapters\TheFabCube\Entities\Card> $cards */
$cards = $adapter->getCards(new CardsSearchCriteria());
```

# Filtering
Filters are used to tell the adapter how we want to filter down the list of cards. Out of the box, a bunch of filters have already been created and registered for you by default.

All filters are under the `\Memuya\Fab\Adapters\TheFabCube\Filters\` namespace and correspond to a property marked as `#[Parameter]` in `\Memuya\Fab\Adapters\TheFabCube\SearchCriteria\Cards\CardsSearchCriteria`.

<details>
<summary>Filters List</summary>

| Filter                                   | Type |
|------------------------------------------|------|
| AbilitiesAndEffectsFilter                | `array<string>` |
| AbilitiesAndEffectsKeywordsFilter        | `array<string>` |
| ArcaneFilter                             | `string` |
| BlitzBannedFilter                        | `bool` |
| BlitzLegalFilter                         | `bool` |
| BlitzLivingLegendFilter                  | `bool` |
| BlitzSuspendedFilter                     | `bool` |
| CardKeywordsFilter                       | `array<string>` |
| CcBannedFilter                           | `bool` |
| CcLegalFilter                            | `bool` |
| CcLivingLegendFilter                     | `bool` |
| CcSuspendedFilter                        | `bool` |
| CommonerBannedFilter                     | `bool` |
| CommonerLegalFilter                      | `bool` |
| CommonerSuspendedFilter                  | `bool` |
| CostFilter                               | `string` |
| DefenceFilter                            | `string` |
| FunctionalTextFilter                     | `string` |
| FunctionalTextPlainFilter                | `string` |
| GrantedKeywordsFilter                    | `string` |
| HealthFilter                             | `string` |
| IntelligenceFilter                       | `string` |
| InteractsWithKeywordsFilter              | `array<string>` |
| LlBannedFilter                           | `bool` |
| LlLegal                                  | `bool` |
| LlRestrictedFilter                       | `bool` |
| NameFilter                               | `string` |
| PitchFilter                              | `\Memuya\Fab\Utilities\CompareWithOperator<Pitch>` |
| PlayedHorizontallyFilter                 | `bool` |
| PowerFilter                              | `string` |
| RemovedKeywordsFilter                    | `string` |
| SetFilter                                | `\Memuya\Fab\Enums\Set` |
| TypeFilter                               | `array<string>` |
| TypeTextFilter                           | `string` |
| UniqueIdFilter                           | `string` |
| UpfBannedFilter                          | `bool` |
</details>

```php
use Memuya\Fab\Utilities\CompareWithOperator;
use Memuya\Fab\Adapters\TheFabCube\SearchCriteria\Cards\CardsSearchCriteria;

// Get all cards that:
// - Cost 1 to play.
// - Pitch for 1.
// - Have an attack power of 3.
$cards = $adapter->getCards(
    new CardsSearchCriteria([
        'cost' => '1',
        'pitch' => new CompareWithOperator(Pitch::One),
        'power' => '3',
    ]),
);
```

To add custom filters, please see the [Adapter - File](https://github.com/Memuya/fabdb-php-sdk/wiki/Adapter-%E2%80%90-File) wiki page.

You can access the `FileAdapter` object via the getter:
```php
/** @var \Memuya\Fab\Adapters\File\FileAdapter $fileAdapter */
$fileAdapter = $adapter->getFileAdapter();
```