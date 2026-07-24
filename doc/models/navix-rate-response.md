
# Navix Rate Response

## Structure

`NavixRateResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `raw_response` | `str` | Optional | - |
| `raw_response_type` | [`RatingResponseFormat`](../../doc/models/rating-response-format.md) | Optional | - |
| `vendor_charges` | [`List[NavixRateCharge]`](../../doc/models/navix-rate-charge.md) | Optional | - |
| `customer_charges` | [`List[NavixRateCharge]`](../../doc/models/navix-rate-charge.md) | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.navix_rate_charge import NavixRateCharge
from freightfinancialswebhookingestionapi.models.navix_rate_response import NavixRateResponse
from freightfinancialswebhookingestionapi.models.rating_response_format import RatingResponseFormat

navix_rate_response = NavixRateResponse(
    raw_response='RawResponse6',
    raw_response_type=RatingResponseFormat.JSON,
    vendor_charges=[
        NavixRateCharge(
            code='Code4',
            description='Description8',
            amount=205.66,
            rate=145.06,
            quantity=153
        )
    ],
    customer_charges=[
        NavixRateCharge(
            code='Code6',
            description='Description0',
            amount=181.98,
            rate=121.38,
            quantity=129.32
        ),
        NavixRateCharge(
            code='Code6',
            description='Description0',
            amount=181.98,
            rate=121.38,
            quantity=129.32
        ),
        NavixRateCharge(
            code='Code6',
            description='Description0',
            amount=181.98,
            rate=121.38,
            quantity=129.32
        )
    ]
)
```

