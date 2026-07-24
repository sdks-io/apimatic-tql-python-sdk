
# Upload Request

*This model accepts additional fields of type Any.*

## Structure

`UploadRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `str` | Optional | - |
| `content_type` | `str` | Optional | - |
| `document_type` | `int` | Optional | - |
| `file_name` | `str` | Optional | - |
| `invoice_number` | `str` | Optional | - |
| `tags` | `Dict[str, str]` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from freightfinancialswebhookingestionapi.models.upload_request import UploadRequest

upload_request = UploadRequest(
    content='content4',
    content_type='contentType6',
    document_type=0,
    file_name='fileName4',
    invoice_number='invoiceNumber0',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

