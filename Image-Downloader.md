> **Important Note:** This is still a work in progress and not yet merged into master.

This package comes with a tool that allows you to download the image URL of any card of your choice via one of the `Adapter`'s also in this package.


# Setup
Create a new instance of the `ImageDownloader` class with the following parameters.

```php
use Memuya\Fab\Downloader\ImageDownloader;
use League\Flysystem\Local\LocalFilesystemAdapter;
use Memuya\Fab\Adapters\TheFabCube\TheFabCubeAdapter;
use Memuya\Fab\Downloader\Extractors\TheFabCubeExtractor;

$downloader = new ImageDownloader(
    adapter: new TheFabCubeAdapter('/path/to/card.json'),
    extractor: new TheFabCubeExtractor(),
    filesystem: new Filesystem(new LocalFilesystemAdapter()),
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
## Download all images
To download all images from the given `Adapter`, use the `downloadAll()` method.

```php
$downloader->downloadAll();
```

## Download for a given set
To download images for a particular set (WTR, ARC, etc), use the `forSet()` method.

```php
use Memuya\Fab\Enums\Set;

$downloader->forSet(Set::WelcomeToRathe);
```

## Download based on filters
You can also filter the list of cards you would like to download using the same filter list that you would use on the given `Adapter` via the `filterBy()` method.

In this example, we only want to download cards that cost 2 and are from the WTR set.

```php
use Memuya\Fab\Enums\Set;

$downloader->filterBy([
    'set' => Set::WelcomeToRathe,
    'cost' => 2,
);
```