# upver

## Overview
`upver` is a simple, command-line utility created to automate the process of updating your flutter project's version number. Ensuring consistency for your builds and releases.

## Installation
As a package distributed via PyPI, `upver` can be installed and updated using `pip`.

Due to `PEP 668` restrictions the use of the `--break-system-packages` flag is required in certain modern Python environments. 

### Installing The Package
```
pip3 install --upgrade upver --break-system-packages
```

### Installing A Specific Version
```
pip3 install --upgrade upver=<version_number> --break-system-packages
```

### Updating The Package
```
pip3 install --upgrade upver --break-system-packages
```

## Usage
From your Flutter project directory you can run the following command. The command will prompt you for the updates while showing the current version numbers.
```
upver
```

## Release Updates

### 1.0.0 - 2025-11-15
- Initial Release
