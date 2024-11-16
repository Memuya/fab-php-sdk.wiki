# FabDB Client
THIS CLIENT NO LONGER WORKS, IS DEPRECATED AND WILL BE REMOVED.

>⚠️ Notice -> https://fabdb.net/ is [shutting down](https://rathetimes.com/articles/fab-db-shutting-down). This client is no longer usable and will be removed.

Use this to access the [FabDB API](https://fabdb.net/resources/api).

```php
use Memuya\Fab\Clients\FabDbClient;

$client = new FabDbClient();
```
## Formatter
You can change the response format by passing a `Formatter` to the client. By default, `JsonFormatter` is used. This is used to also populate the `Accept` request header.

**Please note** that the API does not seem to honor anything but JSON in the `Accept` header. This means only `JsonFormatter` should be used.

List of formatters:
```php
new \Memuya\Fab\Formatter\JsonFormatter; // Accept: application/json
new \Memuya\Fab\Formatter\XmlFormatter; // Accept: application/xml
new \Memuya\Fab\Formatter\CsvFormatter; // Accept: text/csv
```

You can use a formatter via the contructor or the setter method:
```php
// Via the contructor.
$client = new FabDbClient(new JsonFormatter);

// Via the setter.
$client->setFormatter(new JsonFormatter);
```

## List of Cards
Returns a paginated list of cards. See below example for all filtering options. All filtering options are **optional**. If a filter is not valid, an `InvalidCardConfigException` exception in thrown.

For a full list of options please see the API [documentation](https://fabdb.net/resources/api).

```php
use Memuya\Fab\Enums\Set;
use Memuya\Fab\Enums\Pitch;
use Memuya\Fab\Enums\Rarity;
use Memuya\Fab\Enums\HeroClass;
use Memuya\Fab\Exceptions\InvalidCardConfigException;

try {
    $cards = $client->getCards([
        'page' => 1,
        'per_page' => 10,
        'keywords' => 'search terms',
        'cost' => '1',
        'pitch' => Pitch::One,
        'class' => HeroClass::Brute,
        'rarity' => Rarity::Common,
        'set' => Set::WelcomeToRathe,
    ]);
} catch (InvalidCardConfigException $ex) {
    // Handle exception...
}
```
## Return a Card
Search for a card using its identifier.

```php
$client->getCard('ARC000');
```

## Decks
Return information on a given deck.

```php
$client->sendRequest('deck-slug');
```