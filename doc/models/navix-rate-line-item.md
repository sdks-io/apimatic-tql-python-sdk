
# Navix Rate Line Item

## Structure

`NavixRateLineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Optional | - |
| `handling_unit` | `str` | Optional | - |
| `handling_unit_code` | `str` | Optional | - |
| `handling_unit_count` | `float` | Optional | - |
| `weight_unit` | `str` | Optional | - |
| `mclass` | `float` | Optional | - |
| `height` | `float` | Optional | - |
| `width` | `float` | Optional | - |
| `length` | `float` | Optional | - |
| `weight` | `float` | Optional | - |
| `stackable` | `bool` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.navix_rate_line_item import NavixRateLineItem

navix_rate_line_item = NavixRateLineItem(
    description='description0',
    handling_unit='handlingUnit2',
    handling_unit_code='handlingUnitCode4',
    handling_unit_count=63.06,
    weight_unit='weightUnit4'
)
```

