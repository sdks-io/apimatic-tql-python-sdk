
# Load Response Data

*This model accepts additional fields of type Any.*

## Structure

`LoadResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bol_number` | `str` | Optional | - |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `delivery_date` | `date` | Optional | - |
| `load_number` | `str` | Optional | - |
| `pro_number` | `str` | Optional | - |
| `ship_date` | `date` | Optional | - |
| `status` | `int` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.load_response_data import LoadResponseData

load_response_data = LoadResponseData(
    bol_number='bolNumber6',
    carrier=Carrier(
        carrier_name='carrierName0',
        dot_number='dotNumber6',
        mc_number='mcNumber0',
        scac='scac2'
    ),
    delivery_date=dateutil.parser.parse('2016-03-13').date(),
    load_number='loadNumber0',
    pro_number='proNumber4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

