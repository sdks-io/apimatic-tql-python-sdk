
# Invoice Status Response

## Structure

`InvoiceStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`InvoiceStatusResponseData`](../../doc/models/invoice-status-response-data.md) | Optional | - |
| `errors` | `List[str]` | Optional | - |
| `is_success` | `bool` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.invoice_issue import InvoiceIssue
from freightfinancialswebhookingestionapi.models.invoice_status_response import InvoiceStatusResponse
from freightfinancialswebhookingestionapi.models.invoice_status_response_data import InvoiceStatusResponseData

invoice_status_response = InvoiceStatusResponse(
    data=InvoiceStatusResponseData(
        completed_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        currency='currency0',
        documents=[
            125,
            126,
            127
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
        invoice_number='invoiceNumber0',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    errors=[
        'errors7'
    ],
    is_success=False
)
```

