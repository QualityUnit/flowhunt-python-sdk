# IssueScanAgentAccess

What the homepage review found for AI agents and crawlers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bots** | [**List[IssueScanBot]**](IssueScanBot.md) |  | [optional] 
**checks** | [**List[IssueScanCheck]**](IssueScanCheck.md) |  | [optional] 
**score** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_agent_access import IssueScanAgentAccess

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanAgentAccess from a JSON string
issue_scan_agent_access_instance = IssueScanAgentAccess.from_json(json)
# print the JSON string representation of the object
print(IssueScanAgentAccess.to_json())

# convert the object into a dict
issue_scan_agent_access_dict = issue_scan_agent_access_instance.to_dict()
# create an instance of IssueScanAgentAccess from a dict
issue_scan_agent_access_from_dict = IssueScanAgentAccess.from_dict(issue_scan_agent_access_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


