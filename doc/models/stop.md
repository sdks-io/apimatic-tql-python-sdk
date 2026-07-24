
# Stop

## Structure

`Stop`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Address`](../../doc/models/address.md) | Optional | - |
| `sequence` | `int` | Optional | - |
| `stop_type` | `int` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.address import Address
from freightfinancialswebhookingestionapi.models.stop import Stop

stop = Stop(
    location=Address(
        city='city6',
        country='country8',
        line_1='line16',
        line_2='line28',
        name='name4'
    ),
    sequence=210,
    stop_type=82
)
```

