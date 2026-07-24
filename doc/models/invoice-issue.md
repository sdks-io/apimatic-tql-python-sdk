
# Invoice Issue

## Structure

`InvoiceIssue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `str` | Optional | - |
| `created_at` | `datetime` | Optional | - |
| `exception_id` | `uuid\|str` | Optional | - |
| `field` | `str` | Optional | - |
| `message` | `str` | Optional | - |
| `severity` | `int` | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.invoice_issue import InvoiceIssue

invoice_issue = InvoiceIssue(
    code='code6',
    created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    exception_id='000007d0-0000-0000-0000-000000000000',
    field='field8',
    message='message2'
)
```

