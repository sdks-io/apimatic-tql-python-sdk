
# Invoice

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `documents` | [`List[InvoiceDocument]`](../../doc/models/invoice-document.md) | Optional | - |
| `factoring_company_id` | `str` | Optional | - |
| `factoring_company_name` | `str` | Optional | - |
| `has_claim` | `bool` | Optional | - |
| `invoice_number` | `str` | Optional | - |
| `last_updated_at` | `datetime` | Optional | - |
| `load` | [`LoadSlim`](../../doc/models/load-slim.md) | Optional | - |
| `payment` | [`Payment`](../../doc/models/payment.md) | Optional | - |
| `status` | `int` | Optional | - |
| `submitted_at` | `datetime` | Optional | - |
| `uri` | `str` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.invoice import Invoice
from freightfinancialswebhookingestionapi.models.invoice_document import InvoiceDocument

invoice = Invoice(
    carrier=Carrier(
        carrier_name='carrierName0',
        dot_number='dotNumber6',
        mc_number='mcNumber0',
        scac='scac2'
    ),
    documents=[
        InvoiceDocument(
            document_id='00000c0a-0000-0000-0000-000000000000',
            document_type=26
        ),
        InvoiceDocument(
            document_id='00000c0a-0000-0000-0000-000000000000',
            document_type=26
        ),
        InvoiceDocument(
            document_id='00000c0a-0000-0000-0000-000000000000',
            document_type=26
        )
    ],
    factoring_company_id='factoringCompanyId2',
    factoring_company_name='factoringCompanyName8',
    has_claim=False
)
```

