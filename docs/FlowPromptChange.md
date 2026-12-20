# FlowPromptChange

System prompt of one agent before and after a flow version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **str** | Agent node ID | 
**agent_name** | **str** | Agent node name | 
**before** | **str** | System prompt in the previous version, null if the agent is new | [optional] 
**after** | **str** | System prompt in this version, null if the agent was removed | [optional] 

## Example

```python
from flowhunt.models.flow_prompt_change import FlowPromptChange

# TODO update the JSON string below
json = "{}"
# create an instance of FlowPromptChange from a JSON string
flow_prompt_change_instance = FlowPromptChange.from_json(json)
# print the JSON string representation of the object
print(FlowPromptChange.to_json())

# convert the object into a dict
flow_prompt_change_dict = flow_prompt_change_instance.to_dict()
# create an instance of FlowPromptChange from a dict
flow_prompt_change_from_dict = FlowPromptChange.from_dict(flow_prompt_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


