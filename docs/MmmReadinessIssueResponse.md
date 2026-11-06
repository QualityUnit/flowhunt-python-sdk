# MmmReadinessIssueResponse

Represent MmmReadinessIssueResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**severity** | **str** |  | 
**message** | **str** |  | 
**repair_action** | **str** |  | [optional] 
**channel** | **str** |  | [optional] 
**week_start** | **date** |  | [optional] 
**affected_days** | **int** |  | [optional] 
**first_date** | **date** |  | [optional] 
**last_date** | **date** |  | [optional] 
**sample_messages** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_readiness_issue_response import MmmReadinessIssueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmReadinessIssueResponse from a JSON string
mmm_readiness_issue_response_instance = MmmReadinessIssueResponse.from_json(json)
# print the JSON string representation of the object
print(MmmReadinessIssueResponse.to_json())

# convert the object into a dict
mmm_readiness_issue_response_dict = mmm_readiness_issue_response_instance.to_dict()
# create an instance of MmmReadinessIssueResponse from a dict
mmm_readiness_issue_response_from_dict = MmmReadinessIssueResponse.from_dict(mmm_readiness_issue_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


