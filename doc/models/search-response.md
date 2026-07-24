
# Search Response

## Structure

`SearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`PagedResponseOfInvoice`](../../doc/models/paged-response-of-invoice.md) | Optional | - |
| `errors` | `List[str]` | Optional | - |
| `is_success` | `bool` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.carrier import Carrier
from freightfinancialswebhookingestionapi.models.invoice import Invoice
from freightfinancialswebhookingestionapi.models.invoice_document import InvoiceDocument
from freightfinancialswebhookingestionapi.models.paged_response_of_invoice import PagedResponseOfInvoice
from freightfinancialswebhookingestionapi.models.search_response import SearchResponse

search_response = SearchResponse(
    data=PagedResponseOfInvoice(
        page_number=136,
        page_size=164,
        total_count=24,
        total_pages=184,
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
            )
        ]
    ),
    errors=[
        'errors7'
    ],
    is_success=False
)
```

