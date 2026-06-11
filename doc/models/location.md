
# Location

Physical address of the stop.

*This model accepts additional fields of type Any.*

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Facility or company name at this stop. |
| `address` | `str` | Optional | Street address line 1. |
| `address_2` | `str` | Optional | Street address line 2 (suite, unit, dock, etc.). |
| `city` | `str` | Optional | City name. |
| `state` | `str` | Optional | Two-letter state/province code. |
| `postal_code` | `str` | Optional | ZIP or postal code. |
| `country` | `str` | Optional | [ISO 3166-1](https://www.iso.org/iso-3166-country-codes.html) alpha-2 country code.<br><br>**Default**: `"US"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Acme Distribution Center",
  "address": "4289 Ivy Lane",
  "address2": "Suite 200",
  "city": "Cincinnati",
  "state": "OH",
  "postalCode": "45202",
  "country": "US",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

