
# Charge

## Structure

`Charge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `float` | Optional | - |
| `charge_code` | [`ChargeCode`](../../doc/models/charge-code.md) | Optional | - |
| `currency` | `str` | Optional | - |
| `external_id` | `str` | Optional | - |
| `item_id` | `str` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.charge import Charge
from freightfinancialswebhookingestionapi.models.charge_code import ChargeCode

charge = Charge(
    amount=167.2,
    charge_code=ChargeCode(
        description='description6',
        origin=182,
        value='value8'
    ),
    currency='currency8',
    external_id='externalId4',
    item_id='itemId0'
)
```

