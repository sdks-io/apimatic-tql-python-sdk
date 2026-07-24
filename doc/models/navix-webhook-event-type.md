
# Navix Webhook Event Type

## Enumeration

`NavixWebhookEventType`

## Fields

| Name |
|  --- |
| `INVOICE_CREATED` |
| `INVOICE_APPROVED` |
| `DISPUTE_CREATED` |
| `DISPUTE_UPDATED` |
| `DISPUTE_COMMUNICATION_CREATED` |
| `ORDER_APPROVED` |
| `DOCUMENT_APPROVED` |

## Example

```python
from freightfinancialswebhookingestionapi.models.navix_webhook_event_type import NavixWebhookEventType

navix_webhook_event_type = NavixWebhookEventType.DISPUTE_UPDATED
```

