# Rating

```python
rating_api = client.rating
```

## Class Name

`RatingApi`


# Rate Invoice

```python
def rate_invoice(self,
                x_tenant_id,
                body,
                api_version=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `str` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixRateRequest`](../../doc/models/navix-rate-request.md) | Body, Required | Cancellation token. |
| `api_version` | `str` | Query, Optional | - |

## Response Type

**200**: The invoice was rated; the body contains the rated charges.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`NavixRateResponse`](../../doc/models/navix-rate-response.md).

## Example Usage

```python
x_tenant_id = 'X-Tenant-Id8'

body = NavixRateRequest()

result = rating_api.rate_invoice(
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
| 400 | The request body was missing, unparseable, or lacked the invoice/order identifiers. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

