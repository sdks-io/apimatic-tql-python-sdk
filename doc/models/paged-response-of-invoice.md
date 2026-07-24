
# Paged Response of Invoice

## Structure

`PagedResponseOfInvoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page_number` | `int` | Optional | - |
| `page_size` | `int` | Optional | **Constraints**: `>= 1`, `<= 1000` |
| `total_count` | `int` | Optional | - |
| `total_pages` | `int` | Optional | - |
| `results` | [`List[Invoice]`](../../doc/models/invoice.md) | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.invoice import Invoice
from freightfinancialswebhookingestionapi.models.invoice_document import InvoiceDocument
from freightfinancialswebhookingestionapi.models.paged_response_of_invoice import PagedResponseOfInvoice

paged_response_of_invoice = PagedResponseOfInvoice(
    page_number=14,
    page_size=42,
    total_count=98,
    total_pages=194,
    results=[
        Invoice(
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
                )
            ],
            factoring_company_id='factoringCompanyId2',
            factoring_company_name='factoringCompanyName8',
            has_claim=False
        ),
        Invoice(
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
                )
            ],
            factoring_company_id='factoringCompanyId2',
            factoring_company_name='factoringCompanyName8',
            has_claim=False
        ),
        Invoice(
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
                )
            ],
            factoring_company_id='factoringCompanyId2',
            factoring_company_name='factoringCompanyName8',
            has_claim=False
        )
    ]
)
```

