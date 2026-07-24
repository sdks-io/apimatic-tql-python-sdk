
# Assignment Response Data

*This model accepts additional fields of type Any.*

## Structure

`AssignmentResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignment_id` | `uuid\|str` | Optional | - |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `effective_date` | `date` | Optional | - |
| `recorded_at` | `datetime` | Optional | - |
| `status` | `int` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.assignment_response_data import AssignmentResponseData
from freightfinancialswebhookingestionapi.models.carrier import Carrier

assignment_response_data = AssignmentResponseData(
    assignment_id='000005b2-0000-0000-0000-000000000000',
    carrier=Carrier(
        carrier_name='carrierName0',
        dot_number='dotNumber6',
        mc_number='mcNumber0',
        scac='scac2'
    ),
    effective_date=dateutil.parser.parse('2016-03-13').date(),
    recorded_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status=156,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

