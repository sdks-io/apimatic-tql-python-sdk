
# Invoice Document

## Structure

`InvoiceDocument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `document_id` | `uuid\|str` | Optional | - |
| `document_type` | `int` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.invoice_document import InvoiceDocument

invoice_document = InvoiceDocument(
    document_id='00001e6a-0000-0000-0000-000000000000',
    document_type=138
)
```

