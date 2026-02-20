# JSON File Reader
Use this to search from a given JSON file.

This is used as the underlying logic for the `TheFabCubeAdapter` class but can also be used for any other JSON file.

```php
use Memuya\Fab\Readers\Json\FileAdapter;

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
Firstly, we'll need a filter for each parameter we want to be able to filter by. For simplicity, we'll make it so you can only filter by name.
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

Secondly, you'll need a `SearchCriteria` class to determine what properties will be used to filter the list of cards. `SearchCriteria` classes act as way to transfer data in an organized and type-hinted manner to the `Reader`. You'll need one to start querying the JSON file.

Here's an example `SearchCriteria` class that we'll use to determine that we want to be able to search/filter on the `name` property in the JSON file.
```php
namespace Some\Namespace;

use Memuya\Fab\Readers\SearchCriteria;
use Some\Namespace\NameFilter;

class CardsSearchCriteria extends SearchCriteria
{
    #[Filter(NameFilter::class)]
    public string $name;
}
```

That's it! You can now filter your JSON file by name.
```php
$cards = $adapter->searchData([
    'name' => 'first',
]);

echo $cards[0]['name']; // first
```