# CreditAlertSettingsRequest

Low-balance alert threshold for the caller's own account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credit_alert_threshold** | **int** | Credit alert threshold for your balance. When the balance drops to or below this amount, a low-credit email is sent for workspaces you own that have no workspace budget alert (no credit limit, or no workspace credit_alert_threshold), and the dashboard of those without a credit limit shows you a banner when the threshold is above zero. Set to null to use the system default (10% of the credits the plan grants per billing period, a year on annual plans). | [optional] 

## Example

```python
from flowhunt.models.credit_alert_settings_request import CreditAlertSettingsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreditAlertSettingsRequest from a JSON string
credit_alert_settings_request_instance = CreditAlertSettingsRequest.from_json(json)
# print the JSON string representation of the object
print(CreditAlertSettingsRequest.to_json())

# convert the object into a dict
credit_alert_settings_request_dict = credit_alert_settings_request_instance.to_dict()
# create an instance of CreditAlertSettingsRequest from a dict
credit_alert_settings_request_from_dict = CreditAlertSettingsRequest.from_dict(credit_alert_settings_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


