
# Carrier 2

Carrier assigned to this load.

*This model accepts additional fields of type Any.*

## Structure

`Carrier2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier_name` | `str` | Optional | Legal or DBA name of the carrier. |
| `mc_number` | `str` | Optional | Motor Carrier (MC) number. |
| `dot_number` | `str` | Optional | USDOT number. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

