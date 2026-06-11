
# Carrier

Carrier details associated with this invoice.

*This model accepts additional fields of type Any.*

## Structure

`Carrier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Legal or DBA name of the carrier. |
| `dot_number` | `str` | Optional | USDOT number. |
| `mc_number` | `str` | Optional | Motor Carrier (MC) number. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "1107 Xpress Logistics Llc (ga)",
  "dotNumber": "3736800",
  "mcNumber": "1321257",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

