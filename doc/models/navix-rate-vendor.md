
# Navix Rate Vendor

*This model accepts additional fields of type Any.*

## Structure

`NavixRateVendor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `external_id` | `str` | Optional | - |
| `scac` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from freightfinancialswebhookingestionapi.models.navix_rate_vendor import NavixRateVendor

navix_rate_vendor = NavixRateVendor(
    external_id='externalId6',
    scac='SCAC4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

