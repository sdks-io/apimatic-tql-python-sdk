
# Base 64 Document

An optional document to include with the request, encoded as a base64 string.

*This model accepts additional fields of type Any.*

## Structure

`Base64Document`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `str` | Required | Base64-encoded document content. |
| `file_name` | `str` | Required | Original file name including extension. |
| `content_type` | `str` | Required | MIME type of the document. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "content": "JVBERi0xLjQKJcfs...",
  "fileName": "NOA-SwiftLogistics.pdf",
  "contentType": "application/pdf",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

