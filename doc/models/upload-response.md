
# Upload Response

## Structure

`UploadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`UploadResponseData`](../../doc/models/upload-response-data.md) | Optional | - |
| `errors` | `List[str]` | Optional | - |
| `is_success` | `bool` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.upload_response import UploadResponse
from freightfinancialswebhookingestionapi.models.upload_response_data import UploadResponseData

upload_response = UploadResponse(
    data=UploadResponseData(
        document_id='00002416-0000-0000-0000-000000000000',
        invoice_number='invoiceNumber0',
        received_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        tags={
            'key0': 'tags5',
            'key1': 'tags6',
            'key2': 'tags7'
        },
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

