
# Charge Code

## Structure

`ChargeCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Optional | - |
| `origin` | `int` | Optional | - |
| `value` | `str` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.charge_code import ChargeCode

charge_code = ChargeCode(
    description='description2',
    origin=196,
    value='value0'
)
```

