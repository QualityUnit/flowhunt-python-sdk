# AutoRechargeSettingsRequest

Auto-recharge settings for the caller's own account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether auto-recharge is enabled for your account. | 
**threshold** | **int** | Credit balance threshold that triggers a recharge. Required when enabled is true. | [optional] 
**amount** | **int** | Number of credits (scaled by CREDITS_SCALE) to add when the threshold is crossed. Required when enabled is true. Minimum 100 credits. | [optional] 

## Example

```python
from flowhunt.models.auto_recharge_settings_request import AutoRechargeSettingsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AutoRechargeSettingsRequest from a JSON string
auto_recharge_settings_request_instance = AutoRechargeSettingsRequest.from_json(json)
# print the JSON string representation of the object
print(AutoRechargeSettingsRequest.to_json())

# convert the object into a dict
auto_recharge_settings_request_dict = auto_recharge_settings_request_instance.to_dict()
# create an instance of AutoRechargeSettingsRequest from a dict
auto_recharge_settings_request_from_dict = AutoRechargeSettingsRequest.from_dict(auto_recharge_settings_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


