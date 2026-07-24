
# Assignment Response

## Structure

`AssignmentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`AssignmentResponseData`](../../doc/models/assignment-response-data.md) | Optional | - |
| `errors` | `List[str]` | Optional | - |
| `is_success` | `bool` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.assignment_response import AssignmentResponse
from freightfinancialswebhookingestionapi.models.assignment_response_data import AssignmentResponseData
from freightfinancialswebhookingestionapi.models.carrier import Carrier

assignment_response = AssignmentResponse(
    data=AssignmentResponseData(
        assignment_id='00000754-0000-0000-0000-000000000000',
        carrier=Carrier(
            carrier_name='carrierName0',
            dot_number='dotNumber6',
            mc_number='mcNumber0',
            scac='scac2'
        ),
        effective_date=dateutil.parser.parse('2016-03-13').date(),
        recorded_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        status=78,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    errors=[
        'errors9'
    ],
    is_success=False
)
```

