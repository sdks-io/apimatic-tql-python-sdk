
# Carrier Input

*This model accepts additional fields of type Any.*

## Structure

`CarrierInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier_name` | `str` | Optional | Legal or DBA name of the carrier. |
| `mc_number` | `str` | Required | Motor Carrier (MC) number issued by [FMCSA](https://www.fmcsa.dot.gov/). |
| `dot_number` | `str` | Optional | USDOT number issued by [FMCSA](https://www.fmcsa.dot.gov/). |
| `scac` | `str` | Optional | Standard Carrier Alpha Code ([SCAC](https://nmfta.org/registration-listing/scac/)). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "scac": "SWFT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

