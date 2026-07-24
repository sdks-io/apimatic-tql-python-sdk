
# Search Request

## Structure

`SearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier_dot_numbers` | `List[str]` | Optional | - |
| `carrier_mc_numbers` | `List[str]` | Optional | - |
| `carrier_names` | `List[str]` | Optional | - |
| `invoice_numbers` | `List[str]` | Optional | - |
| `last_updated_after` | `datetime` | Optional | - |
| `last_updated_before` | `datetime` | Optional | - |
| `load_numbers` | `List[str]` | Optional | - |
| `page` | `int` | Optional | - |
| `page_size` | `int` | Optional | - |
| `received_after` | `datetime` | Optional | - |
| `received_before` | `datetime` | Optional | - |
| `statuses` | `List[int]` | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.search_request import SearchRequest

search_request = SearchRequest(
    carrier_dot_numbers=[
        'carrierDotNumbers3',
        'carrierDotNumbers2',
        'carrierDotNumbers1'
    ],
    carrier_mc_numbers=[
        'carrierMcNumbers0',
        'carrierMcNumbers1'
    ],
    carrier_names=[
        'carrierNames6'
    ],
    invoice_numbers=[
        'invoiceNumbers0',
        'invoiceNumbers1',
        'invoiceNumbers2'
    ],
    last_updated_after=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
)
```

