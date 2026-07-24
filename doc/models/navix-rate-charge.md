
# Navix Rate Charge

## Structure

`NavixRateCharge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `str` | Optional | - |
| `description` | `str` | Optional | - |
| `amount` | `float` | Optional | - |
| `rate` | `float` | Optional | - |
| `quantity` | `float` | Optional | - |
| `qualifier` | [`RatingChargeQualifier`](../../doc/models/rating-charge-qualifier.md) | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.navix_rate_charge import NavixRateCharge

navix_rate_charge = NavixRateCharge(
    code='Code0',
    description='Description6',
    amount=189.12,
    rate=127.48,
    quantity=136.46
)
```

