# IssueScanAgent

The first audit agent run the scan queued.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | [optional] 
**session_id** | **str** |  | [optional] 
**issues_added** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.issue_scan_agent import IssueScanAgent

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanAgent from a JSON string
issue_scan_agent_instance = IssueScanAgent.from_json(json)
# print the JSON string representation of the object
print(IssueScanAgent.to_json())

# convert the object into a dict
issue_scan_agent_dict = issue_scan_agent_instance.to_dict()
# create an instance of IssueScanAgent from a dict
issue_scan_agent_from_dict = IssueScanAgent.from_dict(issue_scan_agent_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


