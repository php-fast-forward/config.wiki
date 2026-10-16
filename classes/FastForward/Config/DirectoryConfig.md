
Class DirectoryConfig.

Loads and aggregates configuration from a specified directory containing PHP files.
This class MUST validate the target directory and match file names using Laminas glob semantics.
It MAY cache the aggregated result if a cached config file path is provided.

***

* Full name: `\FastForward\Config\DirectoryConfig`
* Parent class: [`\FastForward\Config\LaminasConfigAggregatorConfig`](https://github.com/php-fast-forward/config/wiki/LaminasConfigAggregatorConfig)
* This class implements:
  [`\FastForward\Config\ConfigInterface`](https://github.com/php-fast-forward/config/wiki/ConfigInterface)

## Constants

| Constant    | Visibility | Type   | Value      |
|-------------|------------|--------|------------|
| `PATTERN`   | protected  | string | '{,*}.php' |
| `RECURSIVE` | protected  | bool   | false      |

## Methods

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

Constructs the configuration aggregator.

```php
public __construct(iterable $providers, string|null $cachedConfigFile = null): mixed
```

This constructor SHALL accept a set of configuration providers and an optional cache file path.
Providers MUST be iterable and yield valid configuration arrays.
Generating a cache file additionally requires a truthy config_cache_enabled entry in merged provider output.

**Parameters:**

| Parameter           | Type             | Description                                 |
|---------------------|------------------|---------------------------------------------|
| `$providers`        | **iterable**     | the configuration providers for aggregation |
| `$cachedConfigFile` | **string\|null** | the optional path to a cached config file   |

***
