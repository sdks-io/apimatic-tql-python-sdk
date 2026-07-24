
# Navix Webhook Request

## Structure

`NavixWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `uuid\|str` | Optional | - |
| `mtype` | [`NavixWebhookEventType`](../../doc/models/navix-webhook-event-type.md) | Optional | - |
| `time` | `datetime` | Optional | - |
| `data` | `str` | Optional | - |

## Example

```python
import dateutil.parser

from freightfinancialswebhookingestionapi.models.navix_webhook_event_type import NavixWebhookEventType
from freightfinancialswebhookingestionapi.models.navix_webhook_request import NavixWebhookRequest

navix_webhook_request = NavixWebhookRequest(
    id='000005de-0000-0000-0000-000000000000',
    mtype=NavixWebhookEventType.INVOICE_APPROVED,
    time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    data='data2'
)
```

