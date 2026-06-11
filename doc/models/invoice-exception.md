
# Invoice Exception

A processing exception or discrepancy found during invoice validation.

*This model accepts additional fields of type Any.*

## Structure

`InvoiceException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `exception_id` | `uuid\|str` | Optional | Unique identifier for this exception. |
| `code` | `str` | Optional | Machine-readable exception code. |
| `severity` | [`ExceptionSeverity`](../../doc/models/exception-severity.md) | Optional | Severity level of a processing exception. |
| `message` | `str` | Optional | Human-readable description of the exception. |
| `field` | `str` | Optional | The field or area that triggered the exception, if applicable. |
| `created_at` | `datetime` | Optional | When the exception was identified. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "code": "MISSING_BOL",
  "severity": "Error",
  "message": "Bill of Lading document has not been uploaded for this invoice.",
  "field": "documents",
  "exceptionId": "00000eaa-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

