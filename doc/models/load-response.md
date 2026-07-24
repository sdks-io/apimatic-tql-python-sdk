
# Load Response

## Structure

`LoadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`LoadResponseData`](../../doc/models/load-response-data.md) | Optional | - |
| `errors` | `List[str]` | Optional | - |
| `is_success` | `bool` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.load_response import LoadResponse
from freightfinancialswebhookingestionapi.models.load_response_data import LoadResponseData

load_response = LoadResponse(
    data=LoadResponseData(
        bol_number='bolNumber0',
        carrier=Carrier(
            carrier_name='carrierName0',
            dot_number='dotNumber6',
            mc_number='mcNumber0',
            scac='scac2'
        ),
        delivery_date=dateutil.parser.parse('2016-03-13').date(),
        load_number='loadNumber4',
        pro_number='proNumber8',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    errors=[
        'errors9',
        'errors0',
        'errors1'
    ],
    is_success=False
)
```

