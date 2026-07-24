# Documents

```python
documents_api = client.documents
```

## Class Name

`DocumentsApi`

## Methods

* [Upload Document](../../doc/controllers/documents.md#upload-document)
* [Upload Document Base 64](../../doc/controllers/documents.md#upload-document-base-64)


# Upload Document

```python
def upload_document(self,
                   x_tenant_id,
                   body,
                   api_version=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `str` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | `Any` | Body, Required | Cancellation token. |
| `api_version` | `str` | Query, Optional | - |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```python
x_tenant_id = 'X-Tenant-Id8'

body = jsonpickle.decode('{"key1":"val1","key2":"val2"}')

result = documents_api.upload_document(
    x_tenant_id,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Upload Document Base 64

```python
def upload_document_base_64(self,
                           x_tenant_id,
                           body,
                           api_version=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `str` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`UploadRequest`](../../doc/models/upload-request.md) | Body, Required | Cancellation token. |
| `api_version` | `str` | Query, Optional | - |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```python
x_tenant_id = 'X-Tenant-Id8'

body = UploadRequest()

result = documents_api.upload_document_base_64(
    x_tenant_id,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

