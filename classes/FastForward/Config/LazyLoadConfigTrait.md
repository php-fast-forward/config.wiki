
Trait LazyLoadConfigTrait.

Implements lazy-loading behavior for configuration access.
This trait MUST be used in classes implementing ConfigInterface to defer configuration instantiation
until first usage. It SHALL invoke the implementing class as a callable to obtain the actual config instance.

***

* Full name: `\FastForward\Config\LazyLoadConfigTrait`

## Methods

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
