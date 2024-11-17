# Flesh and Blood Card Library
A library to query and filter a list of cards and communicate with external APIs.

# Supported Clients

| Client          | Description                                                      | Namespace                                     |
|------------------|------------------------------------------------------------------|-----------------------------------------------|
| **~FabDB~**        | ~Communicates with the [FabDB](https://fabdb.net) API.~           | ~`\Memuya\Fab\Clients\FabDb\FabDbClient`~       |
| **The FAB Cube** | Reads and filters from the list of cards provided by The FAB Cube. | `\Memuya\Fab\Clients\TheFabCube\TheFabCubeClient` |
| **File**         | Reads and filters items from a provided JSON file.              | `\Memuya\Fab\Clients\File\FileClient`         |

## FabDB 
Communicates with the [https://fabdb.net](https://fabdb.net) API.
> ⚠️ Notice -> [https://fabdb.net](https://fabdb.net) is [shutting down](https://rathetimes.com/articles/fab-db-shutting-down). This client is no longer usable and will be removed.

See [wiki page](https://github.com/Memuya/fabdb-php-sdk/wiki/Client-%E2%80%90-FabDB) for more information.

## The FAB Cube
A [Git repo](https://github.com/the-fab-cube/flesh-and-blood-cards) that maintains an up-to-date list of Flesh and Blood cards.

An excerpt from their [Git repo](https://github.com/the-fab-cube/flesh-and-blood-cards):
> This repo is intended as a comprehensive, open-source resource for representing all cards and sets from the Flesh and Blood TCG as JSON and CSV files.

See [wiki page](https://github.com/Memuya/fabdb-php-sdk/wiki/Client-%E2%80%90-The-FAB-Cube) for more information.

## File
Can read and filter items from a provided JSON file. This client is used to power any other "file" based client in this repo (which at this time is only The FAB Cube).

See [wiki page](https://github.com/Memuya/fabdb-php-sdk/wiki/Client-%E2%80%90-File) for more information.