
# Load

TQL load details associated with this invoice.

*This model accepts additional fields of type Any.*

## Structure

`Load`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `load_number` | `str` | Optional | The TQL load number. |
| `status` | `str` | Optional | Current status of the underlying TQL load. |
| `pickup_date` | `date` | Optional | Date the load was picked up. |
| `delivery_date` | `date` | Optional | Date the load was delivered. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "loadNumber": "35248158",
  "status": "Delivered",
  "pickupDate": "2026-01-15",
  "deliveryDate": "2026-01-16",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

