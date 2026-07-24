
# Invoice Status Response Data

*This model accepts additional fields of type Any.*

## Structure

`InvoiceStatusResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `completed_at` | `datetime` | Optional | - |
| `currency` | `str` | Optional | - |
| `documents` | `List[int]` | Optional | - |
| `issues` | [`List[InvoiceIssue]`](../../doc/models/invoice-issue.md) | Optional | - |
| `invoice_number` | `str` | Optional | - |
| `load_number` | `str` | Optional | - |
| `received_at` | `datetime` | Optional | - |
| `status` | `int` | Optional | - |
| `total_charge_amount` | `float` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.invoice_issue import InvoiceIssue
from freightfinancialswebhookingestionapi.models.invoice_status_response_data import InvoiceStatusResponseData

invoice_status_response_data = InvoiceStatusResponseData(
    completed_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    currency='currency4',
    documents=[
        163,
        164,
        165
    ],
    issues=[
        InvoiceIssue(
            code='code6',
            created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            exception_id='0000139c-0000-0000-0000-000000000000',
            field='field2',
            message='message8'
        )
    ],
    invoice_number='invoiceNumber4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

