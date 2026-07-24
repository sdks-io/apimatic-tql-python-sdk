
# Payment

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `str` | Optional | - |
| `due_date` | `date` | Optional | - |
| `invoice_amount` | `float` | Optional | - |
| `paid_amount` | `float` | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.payment import Payment

payment = Payment(
    currency='currency6',
    due_date=dateutil.parser.parse('2016-03-13').date(),
    invoice_amount=88.04,
    paid_amount=106.6
)
```

