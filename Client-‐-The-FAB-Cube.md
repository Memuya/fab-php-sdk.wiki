# The FAB Cube
The FAB Cube is a repository that stores an up-to-date list of all Flesh and blood cards. To start using this client, you will need to download `card.json` from their [Git repo](https://github.com/the-fab-cube/flesh-and-blood-cards/tree/develop/json).

Here's the link to the raw JSON for English printed cards.
```
https://raw.githubusercontent.com/the-fab-cube/flesh-and-blood-cards/refs/heads/develop/json/english/card.json
```

To get start, firstly you will need to create a new client and point it to the JSON file.
```php
use Memuya\Fab\Clients\TheFabCube\TheFabCubeClient;

$client = new TheFabCubeClient('/path/to/card.json');
```

# Single Card
To retrieve a single card by name, you can use the `getCard()` method.
```php
/** @var \Memuya\Fab\Clients\TheFabCube\Entities\Card $card */
$card = $client->getCard('Luminaris');

// Optionally, you may specify a key to search as the second argument. By default, it will use the 'name' key.
// For example, for whatever reason, you can filter the list by `cost = 1` and return the first result.
$card = $client->getCard('1', 'cost');
```

# Card List
To retrieve a list of cards, you can use the `getCards()` method. When you pass no filters to this method it will return all cards stored in the JSON file.
```php
/** @var array<\Memuya\Fab\Clients\TheFabCube\Entities\Card> $cards */
$cards = $client->getCards();
```

# Filtering
Filters are used to tell the client how we want to filter down the list of cards. Out of the box, a bunch of filters have already been created and registered for you by default.
| Filter    | Type | Description |
| -------- | ------- | ------- |
| CostFilter  | string | Checks for exact match on the `cost` field.    |
| NameFilter | string | Checks for a wild card match on the `name` field.     |
| PitchFilter    | `\Memuya\Fab\Enums\Pitch` | Checks for exact match on the `pitch` field.    |
| PowerFilter  | string | Checks for exact match on the `power` field.    |
| SetNumberFilter | string | Checks for exact match on the `printings.set_id` field.     |
| TypeFilter    | array\<string> | Checks for the inclusion of a type on the `types` field.    |

```php
// Get all cards that:
// - Cost 1 to play.
// - Pitch for 1.
// - Have an attack power of 3.
$cards = $client->getCards([
    'cost' => '2',
    'pitch' => Pitch::Three,
    'power' => '3',
]);
```

To add custom filters, please see the [Client - File](https://github.com/Memuya/fabdb-php-sdk/wiki/Client-%E2%80%90-File) wiki page.

You can access the `FileClient` object via the getter:
```php
/** @var \Memuya\Fab\Clients\File\FileClient $fileClient */
$fileClient = $client->getFileClient();
```