
# Charge Input

A single carrier charge line item. The `chargeCode` object identifies the charge type and its originating standard or system.

*This model accepts additional fields of type Any.*

## Structure

`ChargeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `charge_code` | [`ChargeCode`](../../doc/models/charge-code.md) | Required | Structured charge code identifying the type of charge and the standard or system it originates from. Allows carriers, factors, and industry standards to coexist on the same invoice. |
| `amount` | `float` | Required | Monetary amount of the charge. |
| `item_id` | `str` | Optional | Optional reference to an `InvoiceItemInput.itemId`, linking this charge to a specific freight item. |
| `currency` | `str` | Optional | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) currency code. Defaults to USD.<br><br>**Default**: `"USD"` |
| `external_id` | `str` | Optional | The factoring company's own identifier for this charge line item. Echoed back in responses for reconciliation. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "chargeCode": {
    "origin": "SAC",
    "value": "420",
    "description": "Fuel Surcharge",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "amount": 250.0,
  "itemId": "ITEM-001",
  "currency": "USD",
  "externalId": "CHG-FUEL-001",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

