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
Firstly, you'll need a `SearchCriteria` class to determine what properties will be used to filter the list of cards. `SearchCriteria` classes act as way to transfer data in an organized and type-hinted manner to the `Adapter`. You'll need one to start querying the JSON file.

Here's an example `SearchCriteria` class that we'll use to determine that we want to be able to search/filter on the `name` and `cost` properties in the JSON file.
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

Now we can register the filter to the `FileAdapter`.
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
```

That's it! You can now filter your JSON file by name.
```php
$cards = $adapter->getCards([
    'name' => 'first',
]);

echo $cards[0]['name']; // first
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