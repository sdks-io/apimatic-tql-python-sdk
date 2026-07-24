
# Line Item

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Optional | - |
| `freight_class` | `float` | Optional | - |
| `handling_unit` | `str` | Optional | - |
| `handling_unit_count` | `int` | Optional | - |
| `item_id` | `str` | Optional | - |
| `weight` | `float` | Optional | - |
| `weight_unit` | `str` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.line_item import LineItem

line_item = LineItem(
    description='description6',
    freight_class=75.32,
    handling_unit='handlingUnit8',
    handling_unit_count=84,
    item_id='itemId2'
)
```

