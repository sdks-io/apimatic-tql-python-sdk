
# Navix Rate Request

## Structure

`NavixRateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `str` | Optional | - |
| `freight_charge_terms` | `str` | Optional | - |
| `external_order_id` | `str` | Optional | - |
| `ship_date` | `datetime` | Optional | - |
| `delivery_date` | `datetime` | Optional | - |
| `customer` | [`NavixRateCustomer`](../../doc/models/navix-rate-customer.md) | Optional | - |
| `vendor` | [`NavixRateVendor`](../../doc/models/navix-rate-vendor.md) | Optional | - |
| `vendor_charges` | [`List[NavixRateRequestedCharge]`](../../doc/models/navix-rate-requested-charge.md) | Optional | - |
| `stops` | [`List[NavixRateStop]`](../../doc/models/navix-rate-stop.md) | Optional | - |
| `line_items` | [`List[NavixRateLineItem]`](../../doc/models/navix-rate-line-item.md) | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.navix_rate_request import NavixRateRequest

navix_rate_request = NavixRateRequest(
    uuid='uuid6',
    freight_charge_terms='freightChargeTerms0',
    external_order_id='externalOrderId0',
    ship_date=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    delivery_date=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
)
```

