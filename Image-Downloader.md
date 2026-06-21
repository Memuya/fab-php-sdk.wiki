This package comes with a tool that allows you to download the image URL of any card of your choice via one of the `Adapter`'s also in this package.


# Setup
Create a new instance of the `ImageDownloader` class with the following parameters.

```php
use Memuya\Fab\Downloader\ImageDownloader;
use Memuya\Fab\Readers\Json\FileJsonReader;
use Memuya\Fab\Adapters\TheFabCube\Entities\Card;
use League\Flysystem\Local\LocalFilesystemAdapter;
use Memuya\Fab\Adapters\TheFabCube\TheFabCubeAdapter;
use Memuya\Fab\Downloader\Extractors\TheFabCubeExtractor;

$downloader = new ImageDownloader(
    adapter: new TheFabCubeAdapter(new FileJsonReader('/path/to/card.json'))->mapTo(Card::class),
    extractor: new TheFabCubeExtractor(),
    filesystem: new Filesystem(new LocalFilesystemAdapter('/path/to/images')),
);
```

**`adapter`**

The adapter in which you want to download the images from. The data that is read from the adapter must have the image URL present for each card.

**`filesystem`**

The filesystem you want to write the images to. This package supports `LocalFilesystemAdapter` and `InMemoryFilesystemAdapter`. Please see [the official docs](https://flysystem.thephpleague.com/docs/) for all supported filesystems you may use.

**`extractor`**

The extractor to use. Extractors are used to tell the `ImageDownloader` how to deal with extracting the image URL from the given adapter.

For example, there is a built-in extractor for `TheFabCubeAdapter` that knows where to find the image URL for each card.

```php
class TheFabCubeExtractor implements ImageUrlExtractor
{
    public function __invoke(): Closure
    {
        /** @return array<string> */
        return function (Card $card): array {
            return array_map(
                fn(Printing $printing) => $printing->imageUrl,
                $card->printings,
            );
        };
    }
}
```
If you're using your own `Adapter`, you can create a extractor for it by creating a class that implements the `\Memuya\Fab\Downloader\Extractors\ImageUrlExtractor` interface.

# Usage
## Download based on filters
You can also filter the list of cards you would like to download using the same `SearchCriteria` that you would use on the given `Adapter` via the `filterBy()` method.

In this example, we only want to download cards that cost `2` and are from the `WTR` set.

```php
use Memuya\Fab\Enums\Set;
use Memuya\Fab\Adapters\TheFabCube\SearchCriteria\Cards\TheFabCubeSearchCriteria;

$downloader->filterBy(
    new TheFabCubeSearchCriteria([
        'set' => Set::WelcomeToRathe,
        'cost' => 2,
    ])
);
```

If you want to download all images, simply provide no arguments to your `SearchCriteria`.

```php
use Memuya\Fab\Enums\Set;
use Memuya\Fab\Adapters\TheFabCube\SearchCriteria\Cards\TheFabCubeSearchCriteria;

$downloader->filterBy(new TheFabCubeSearchCriteria());
```