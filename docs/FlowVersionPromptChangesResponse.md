# FlowVersionPromptChangesResponse

Agents whose system prompt changed in a flow version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_nr** | **int** | Version number | 
**previous_version_nr** | **int** | Version compared against, null if there is no earlier version | [optional] 
**changes** | [**List[FlowPromptChange]**](FlowPromptChange.md) | Agents whose system prompt differs from the previous version | 

## Example

```python
from flowhunt.models.flow_version_prompt_changes_response import FlowVersionPromptChangesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FlowVersionPromptChangesResponse from a JSON string
flow_version_prompt_changes_response_instance = FlowVersionPromptChangesResponse.from_json(json)
# print the JSON string representation of the object
print(FlowVersionPromptChangesResponse.to_json())

# convert the object into a dict
flow_version_prompt_changes_response_dict = flow_version_prompt_changes_response_instance.to_dict()
# create an instance of FlowVersionPromptChangesResponse from a dict
flow_version_prompt_changes_response_from_dict = FlowVersionPromptChangesResponse.from_dict(flow_version_prompt_changes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


