
# Submit Invoice Request

## Structure

`SubmitInvoiceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `carrier_invoice_number` | `str` | Optional | - |
| `charges` | [`List[Charge]`](../../doc/models/charge.md) | Optional | - |
| `factoring_company` | [`FactoringCompany`](../../doc/models/factoring-company.md) | Optional | - |
| `invoice_date` | `date` | Optional | - |
| `invoice_due_date` | `date` | Optional | - |
| `invoice_number` | `str` | Optional | - |
| `items` | [`List[LineItem]`](../../doc/models/line-item.md) | Optional | - |
| `load_number` | `str` | Optional | - |
| `payment_terms` | `str` | Optional | - |
| `reference_numbers` | [`List[ReferenceNumber]`](../../doc/models/reference-number.md) | Optional | - |
| `stops` | [`List[Stop]`](../../doc/models/stop.md) | Optional | - |
| `mtype` | `int` | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.charge import Charge
from freightfinancialswebhookingestionapi.models.charge_code import ChargeCode
from freightfinancialswebhookingestionapi.models.factoring_company import FactoringCompany
from freightfinancialswebhookingestionapi.models.submit_invoice_request import SubmitInvoiceRequest

submit_invoice_request = SubmitInvoiceRequest(
    carrier=Carrier(
        carrier_name='carrierName0',
        dot_number='dotNumber6',
        mc_number='mcNumber0',
        scac='scac2'
    ),
    carrier_invoice_number='carrierInvoiceNumber6',
    charges=[
        Charge(
            amount=72.98,
            charge_code=ChargeCode(
                description='description6',
                origin=182,
                value='value8'
            ),
            currency='currency6',
            external_id='externalId8',
            item_id='itemId2'
        ),
        Charge(
            amount=72.98,
            charge_code=ChargeCode(
                description='description6',
                origin=182,
                value='value8'
            ),
            currency='currency6',
            external_id='externalId8',
            item_id='itemId2'
        ),
        Charge(
            amount=72.98,
            charge_code=ChargeCode(
                description='description6',
                origin=182,
                value='value8'
            ),
            currency='currency6',
            external_id='externalId8',
            item_id='itemId2'
        )
    ],
    factoring_company=FactoringCompany(
        company_name='companyName2',
        email='email6',
        phone='phone0'
    ),
    invoice_date=dateutil.parser.parse('2016-03-13').date()
)
```

