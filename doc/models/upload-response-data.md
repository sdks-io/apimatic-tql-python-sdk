
# Upload Response Data

*This model accepts additional fields of type Any.*

## Structure

`UploadResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `document_id` | `uuid\|str` | Optional | - |
| `invoice_number` | `str` | Optional | - |
| `received_at` | `datetime` | Optional | - |
| `tags` | `Dict[str, str]` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from freightfinancialswebhookingestionapi.models.upload_response_data import UploadResponseData

upload_response_data = UploadResponseData(
    document_id='000015e2-0000-0000-0000-000000000000',
    invoice_number='invoiceNumber4',
    received_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    tags={
        'key0': 'tags9',
        'key1': 'tags0',
        'key2': 'tags1'
    },
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

