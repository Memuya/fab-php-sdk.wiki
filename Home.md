# Flesh and Blood Card Library
A library to query and filter a list of cards and communicate with external APIs.

# Supported Adapters

| Adapter          | Description                                                      | Namespace                                     |
|------------------|------------------------------------------------------------------|-----------------------------------------------|
| **The FAB Cube** | Reads and filters from the list of cards provided by The FAB Cube. | `\Memuya\Fab\Adapter\TheFabCube\TheFabCubeAdapter` |
| **File**         | Reads and filters items from a provided JSON file.              | `\Memuya\Fab\Adapter\File\FileAdapter`         |

## The FAB Cube
A [Git repo](https://github.com/the-fab-cube/flesh-and-blood-cards) that maintains an up-to-date list of Flesh and Blood cards.

An excerpt from their [Git repo](https://github.com/the-fab-cube/flesh-and-blood-cards):
> This repo is intended as a comprehensive, open-source resource for representing all cards and sets from the Flesh and Blood TCG as JSON and CSV files.

See [wiki page](https://github.com/Memuya/fabdb-php-sdk/wiki/Adapter-%E2%80%90-The-FAB-Cube) for more information.

## File
Can read and filter items from a provided JSON file. This adapter is used to power any other "file" based adapter in this repo (which at this time is only The FAB Cube).

See [wiki page](https://github.com/Memuya/fabdb-php-sdk/wiki/Adapter-%E2%80%90-File) for more information.