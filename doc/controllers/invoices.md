# Invoices

```python
invoices_api = client.invoices
```

## Class Name

`InvoicesApi`

## Methods

* [Submit Invoice](../../doc/controllers/invoices.md#submit-invoice)
* [Search Invoices](../../doc/controllers/invoices.md#search-invoices)
* [Get Invoice Status](../../doc/controllers/invoices.md#get-invoice-status)


# Submit Invoice

```python
def submit_invoice(self,
                  x_tenant_id,
                  body,
                  api_version=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `str` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SubmitInvoiceRequest`](../../doc/models/submit-invoice-request.md) | Body, Required | Cancellation token. |
| `api_version` | `str` | Query, Optional | - |

## Response Type

**202**: Invoice accepted for asynchronous processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SubmitInvoiceResponse`](../../doc/models/submit-invoice-response.md).

## Example Usage

```python
x_tenant_id = 'X-Tenant-Id8'

body = SubmitInvoiceRequest()

result = invoices_api.submit_invoice(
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
| 400 | The request body is missing required fields or contains invalid data. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Search Invoices

```python
def search_invoices(self,
                   x_tenant_id,
                   body,
                   api_version=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `str` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SearchRequest`](../../doc/models/search-request.md) | Body, Required | Cancellation token. |
| `api_version` | `str` | Query, Optional | - |

## Response Type

**200**: Paginated list of matching invoices.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SearchResponse`](../../doc/models/search-response.md).

## Example Usage

```python
x_tenant_id = 'X-Tenant-Id8'

body = SearchRequest()

result = invoices_api.search_invoices(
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
| 400 | Invalid filter criteria or pagination parameters. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Get Invoice Status

```python
def get_invoice_status(self,
                      invoice_number,
                      x_tenant_id,
                      api_version=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_number` | `str` | Template, Required | The factoring company's invoice number. |
| `x_tenant_id` | `str` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `api_version` | `str` | Query, Optional | - |

## Response Type

**200**: Invoice status retrieved successfully.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`InvoiceStatusResponse`](../../doc/models/invoice-status-response.md).

## Example Usage

```python
invoice_number = 'invoiceNumber0'

x_tenant_id = 'X-Tenant-Id8'

result = invoices_api.get_invoice_status(
    invoice_number,
    x_tenant_id
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | No invoice exists with the specified invoice number. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

