
Class RecursiveDirectoryConfig.

Extends DirectoryConfig to support recursive loading of configuration files from a root directory.
This class SHALL match PHP files at every depth using the parent directory traversal.

***

* Full name: `\FastForward\Config\RecursiveDirectoryConfig`
* Parent class: [`\FastForward\Config\DirectoryConfig`](https://github.com/php-fast-forward/config/wiki/DirectoryConfig)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Constants

| Constant    | Visibility | Type   | Value   |
|-------------|------------|--------|---------|
| `PATTERN`   | protected  | string | '*.php' |
| `RECURSIVE` | protected  | bool   | true    |

## Inherited methods

### __invoke

Implementing class MUST define the __invoke() method to return a ConfigInterface instance.

```php
public __invoke(): \FastForward\Config\ConfigInterface
```

* This method is **abstract**.
**Return Value:**

the actual configuration instance

***

### get

Retrieves a configuration value by key.

```php
public get(string $key, mixed|null $default = null): mixed
```

**Parameters:**

| Parameter  | Type            | Description                               |
|------------|-----------------|-------------------------------------------|
| `$key`     | **string**      | the configuration key to retrieve         |
| `$default` | **mixed\|null** | the default value if the key is not found |

**Return Value:**

the value of the configuration key or the default

***

### has

Checks for existence of a configuration key.

```php
public has(string $key): bool
```

**Parameters:**

| Parameter | Type       | Description                    |
|-----------|------------|--------------------------------|
| `$key`    | **string** | the configuration key to check |

**Return Value:**

TRUE if the key exists, FALSE otherwise

***

### set

Sets configuration data.

```php
public set(array|\FastForward\Config\ConfigInterface|string $key, mixed|null $value = null): void
```

**Parameters:**

| Parameter | Type                                                   | Description                                  |
|-----------|--------------------------------------------------------|----------------------------------------------|
| `$key`    | **array\|\FastForward\Config\ConfigInterface\|string** | the key or set of keys/values to set         |
| `$value`  | **mixed\|null**                                        | the value to set if a single key is provided |

***

### remove

Removes a configuration key.

```php
public remove(string $key): void
```

**Parameters:**

| Parameter | Type       | Description                     |
|-----------|------------|---------------------------------|
| `$key`    | **string** | the configuration key to remove |

***

### toArray

Exports the entire configuration to an array.

```php
public toArray(): array
```

**Return Value:**

the configuration as an associative array

***

### getIterator

Retrieves an iterator for traversing the configuration data.

```php
public getIterator(): \Traversable
```

**Return Value:**

an iterator over the configuration

***

### __construct

Constructs a DirectoryConfig instance.

```php
public __construct(string $directory, string|null $cachedConfigFile = null): mixed
```

This constructor SHALL validate the specified directory, and initialize
the Laminas config aggregator with a lazy file provider using the defined pattern.
An existing cache file SHALL be reused when provided.
Generating a cache file additionally requires a truthy config_cache_enabled entry.

**Parameters:**

| Parameter           | Type             | Description                                                    |
|---------------------|------------------|----------------------------------------------------------------|
| `$directory`        | **string**       | the directory path from which to load configuration files      |
| `$cachedConfigFile` | **string\|null** | optional path to a cache file for the aggregated configuration |

**Throws:**

if the directory is not valid or not readable
- [`InvalidArgumentException`](https://github.com/php-fast-forward/config/wiki/InvalidArgumentException)

***
