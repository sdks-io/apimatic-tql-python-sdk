
# Submit Invoice Response

## Structure

`SubmitInvoiceResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`SubmitInvoiceResponseData`](../../doc/models/submit-invoice-response-data.md) | Optional | - |
| `errors` | `List[str]` | Optional | - |
| `is_success` | `bool` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.submit_invoice_response import SubmitInvoiceResponse
from freightfinancialswebhookingestionapi.models.submit_invoice_response_data import SubmitInvoiceResponseData

submit_invoice_response = SubmitInvoiceResponse(
    data=SubmitInvoiceResponseData(
        invoice_number='invoiceNumber0',
        received_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        status=78,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    errors=[
        'errors1'
    ],
    is_success=False
)
```

