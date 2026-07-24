
# Assignment Request

## Structure

`AssignmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `document` | [`UploadRequest`](../../doc/models/upload-request.md) | Optional | - |
| `effective_date` | `date` | Optional | - |
| `status` | `int` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.assignment_request import AssignmentRequest
from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.upload_request import UploadRequest

assignment_request = AssignmentRequest(
    carrier=Carrier(
        carrier_name='carrierName0',
        dot_number='dotNumber6',
        mc_number='mcNumber0',
        scac='scac2'
    ),
    document=UploadRequest(
        content='content0',
        content_type='contentType2',
        document_type=98,
        file_name='fileName0',
        invoice_number='invoiceNumber6',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    effective_date=dateutil.parser.parse('2016-03-13').date(),
    status=236
)
```

