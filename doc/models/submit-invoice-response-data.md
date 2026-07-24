
# Submit Invoice Response Data

*This model accepts additional fields of type Any.*

## Structure

`SubmitInvoiceResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_number` | `str` | Optional | - |
| `received_at` | `datetime` | Optional | - |
| `status` | `int` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.submit_invoice_response_data import SubmitInvoiceResponseData

submit_invoice_response_data = SubmitInvoiceResponseData(
    invoice_number='invoiceNumber8',
    received_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status=80,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

