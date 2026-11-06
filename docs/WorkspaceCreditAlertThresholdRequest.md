# WorkspaceCreditAlertThresholdRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credit_alert_threshold** | **int** | Workspace-budget credit alert threshold, used when the workspace has a credit limit. When the remaining workspace budget drops to or below this amount, the low-credit email is sent, and the dashboard shows a banner when the threshold is above zero. Set to null to turn the budget alert off, so the owner&#39;s own account alert applies. The account-balance alert is set with PUT /v2/credits/alert. | [optional] 

## Example

```python
from flowhunt.models.workspace_credit_alert_threshold_request import WorkspaceCreditAlertThresholdRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceCreditAlertThresholdRequest from a JSON string
workspace_credit_alert_threshold_request_instance = WorkspaceCreditAlertThresholdRequest.from_json(json)
# print the JSON string representation of the object
print(WorkspaceCreditAlertThresholdRequest.to_json())

# convert the object into a dict
workspace_credit_alert_threshold_request_dict = workspace_credit_alert_threshold_request_instance.to_dict()
# create an instance of WorkspaceCreditAlertThresholdRequest from a dict
workspace_credit_alert_threshold_request_from_dict = WorkspaceCreditAlertThresholdRequest.from_dict(workspace_credit_alert_threshold_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


