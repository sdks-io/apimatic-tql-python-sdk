
# Load Slim

## Structure

`LoadSlim`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `delivery_date` | `date` | Optional | - |
| `load_number` | `str` | Optional | - |
| `pickup_date` | `date` | Optional | - |
| `status` | `str` | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.load_slim import LoadSlim

load_slim = LoadSlim(
    delivery_date=dateutil.parser.parse('2016-03-13').date(),
    load_number='loadNumber4',
    pickup_date=dateutil.parser.parse('2016-03-13').date(),
    status='status2'
)
```

