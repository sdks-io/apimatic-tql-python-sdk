
# Navix Rate Stop

## Structure

`NavixRateStop`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Optional | - |
| `city` | `str` | Optional | - |
| `state_code` | `str` | Optional | - |
| `zip` | `str` | Optional | - |
| `country_code` | `str` | Optional | - |

## Example

```python
from freightfinancialswebhookingestionapi.models.navix_rate_stop import NavixRateStop

navix_rate_stop = NavixRateStop(
    mtype='type2',
    city='city2',
    state_code='stateCode8',
    zip='zip8',
    country_code='countryCode6'
)
```

