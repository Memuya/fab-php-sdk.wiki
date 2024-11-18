# File Client
Use this to search from a given JSON file.

This client is used as the underlying logic for the `TheFabCubeClient` class but can also be used for any other JSON file.

```php
use Memuya\Fab\Clients\FileClient;

$client = new FileClient('/path/to/card.json');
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

# Register `Config` Classes
Firstly, you'll need a `Config` class for each type of config that is currently allowed. `Config` classes act as way to transfer data is an organised and type-hinted manner to the `Client`. You'll need one for both `MultiCard` and `SingleCard` config.

Here's an example `Config` class that we'll register to `MultiCard`.
```php
namespace Some\Namespace;

use Memuya\Fab\Clients\Config;

class CardsConfig extends Config
{
    #[Parameter]
    public string $name;

    #[Parameter]
    public string $cost;
}
```

Here's an example `Config` class that we'll register to `SingleCard`.
```php
namespace Some\Namespace;

use Memuya\Fab\Clients\Config;

class CardConfig extends Config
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

use Memuya\Fab\Clients\File\Filters\Filterable;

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

Now we can register both the `Config` classes and the filter to the `FileClient`.
```php
// Append to the already registered filters.
$client->registerFilters([
    new \Some\Namespace\NameFilter(),
]);

// Or if you want to completely override all registered filters, you can pass the filters into the constructor to start fresh.
$client = new FileClient(
    filepath: '/path/to/card.json',
    filters: [
        new \Some\Namespace\NameFilter(),
    ],
);

// FileClient::getCards() will now use CardsConfig to see what it can query.
$client->registerConfig(
    type: \Memuya\Fab\Clients\File\ConfigType::MultiCard,
    config: \Some\Namespace\CardsConfig::class,
);

// FileClient::getCard() will now use CardConfig to see what it can query.
$client->registerConfig(
    type: \Memuya\Fab\Clients\File\ConfigType::SingleCard,
    config: \Some\Namespace\CardConfig::class,
);
```

That's it! You can now filter your JSON file by name.
```php
$cards = $client->getCards([
    'name' => 'first',
]);

echo $cards[0]['name']; // first

$card = $client->getCard('second');

echo $card['name']; // second
```

# Lower Level Control
If you want to do your own filtering without conforming with the `Client` interface, you can use `FileClient::filterList()` directly with any `Config` you wish.

```php
use Memuya\Fab\Clients\FileClient;

$client = new FileClient('/path/to/file.json');
$filteredListOfCardsFromFile = $client->filterList(
    new SomeOtherConfig([
        'some_field' => 'some_value',
    ])
);
```