# File Adapter
Use this to search from a given JSON file.

This adapter is used as the underlying logic for the `TheFabCubeAdapter` class but can also be used for any other JSON file.

```php
use Memuya\Fab\Adapter\FileAdapter;

$adapter = new FileAdapter('/path/to/card.json');
```

For our examples below, we'll assume this is the contents of the `/path/to/card.json` file.
```json
[
    {
        "name": "first",
        "cost": "1"
    },
    {
        "name": "second",
        "cost": "2"
    }
]
```

# Register `SearchCriteria` Classes
Firstly, you'll need a `SearchCriteria` class for each type of search criteria that is currently allowed. `SearchCriteria` classes act as way to transfer data in an organized and type-hinted manner to the `Adapter`. You'll need one for both `MultiCard` and `SingleCard` criteria.

Here's an example `SearchCriteria` class that we'll register to `MultiCard`.
```php
namespace Some\Namespace;

use Memuya\Fab\Adapters\SearchCriteria;

class CardsSearchCriteria extends SearchCriteria
{
    #[Parameter]
    public string $name;

    #[Parameter]
    public string $cost;
}
```

Here's an example `Adapter` class that we'll register to `SingleCard`.
```php
namespace Some\Namespace;

use Memuya\Fab\Adapters\SearchCriteria;

class CardSearchCriteria extends SearchCriteria
{
    #[Parameter]
    public string $name;

    #[Parameter]
    public string $cost;
}
```
We'll then need a filter for each parameter we want to be able to filter by. For simplicity, we'll make it so you can only filter by name.
```php
namespace Some\Namespace;

use Memuya\Fab\Adapters\File\Filters\Filterable;

class NameFilter implements Filterable
{
    /**
     * @inheritDoc
     */
    public function canResolve(array $filters): bool
    {
        return isset($filters['name']) && ! is_null($filters['name']);
    }

    /**
     * @inheritDoc
     */
    public function applyTo(array $data, array $filters): array
    {
        return array_filter($data, function ($card) use ($filters) {
            return str_contains($card['name'], $filters['name']);
        });
    }
}
```

Now we can register both the `Config` classes and the filter to the `FileAdapter`.
```php
// Append to the already registered filters.
$adapter->registerFilters([
    new \Some\Namespace\NameFilter(),
]);

// Or if you want to completely override all registered filters, you can pass the filters into the constructor to start fresh.
$adapter = new FileAdapter(
    filepath: '/path/to/card.json',
    filters: [
        new \Some\Namespace\NameFilter(),
    ],
);

// FileAdapter::getCards() will now use CardsSearchCriteria to see what it can query.
$adapter->registerConfig(
    type: \Memuya\Fab\Adapters\File\SearchCriteriaType::MultiCard,
    config: \Some\Namespace\CardsSearchCriteria::class,
);

// FileAdapter::getCard() will now use CardSearchCriteria to see what it can query.
$adapter->registerConfig(
    type: \Memuya\Fab\Adapter\File\SearchCriteriaType::SingleCard,
    config: \Some\Namespace\CardSearchCriteria::class,
);
```

That's it! You can now filter your JSON file by name.
```php
$cards = $adapter->getCards([
    'name' => 'first',
]);

echo $cards[0]['name']; // first

$card = $adapter->getCard('second');

echo $card['name']; // second
```

# Lower Level Control
If you want to do your own filtering without conforming with the `Adapter` interface, you can use `FileAdapter::filterList()` directly with any `SearchCriteria` you wish.

```php
use Memuya\Fab\Adapters\FileAdapter;

$adapter = new FileAdapter('/path/to/file.json');
$filteredListOfCardsFromFile = $adapter->filterList(
    new SomeOtherSearchCriteria([
        'some_field' => 'some_value',
    ])
);
```