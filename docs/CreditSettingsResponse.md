# CreditSettingsResponse

The user's own auto-recharge and low-balance-alert settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auto_recharge_enabled** | **bool** | Whether auto-recharge is enabled for your account | 
**auto_recharge_threshold** | **int** | Credit balance (scaled by CREDITS_SCALE) that triggers a recharge | [optional] 
**auto_recharge_amount** | **int** | Credits (scaled by CREDITS_SCALE) added by each recharge | [optional] 
**credit_alert_threshold** | **int** | Balance (scaled by CREDITS_SCALE) at or below which the low-credit alert is sent; null means the system default | [optional] 

## Example

```python
from flowhunt.models.credit_settings_response import CreditSettingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CreditSettingsResponse from a JSON string
credit_settings_response_instance = CreditSettingsResponse.from_json(json)
# print the JSON string representation of the object
print(CreditSettingsResponse.to_json())

# convert the object into a dict
credit_settings_response_dict = credit_settings_response_instance.to_dict()
# create an instance of CreditSettingsResponse from a dict
credit_settings_response_from_dict = CreditSettingsResponse.from_dict(credit_settings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


