
Creates a unified configuration object from various sources.

This function SHALL normalize and aggregate mixed input types such as arrays,
directories, and Laminas configuration providers into a single configuration instance.

***

* Full name: `config`
* Defined in: `src/functions.php`

## Parameters

| Parameter  | Type                                                   | Description                |
|------------|--------------------------------------------------------|----------------------------|
| `$configs` | **array\|\FastForward\Config\ConfigInterface\|string** | The configuration sources. |

## Return Value

**\FastForward\Config\ConfigInterface**

the aggregated configuration instance
