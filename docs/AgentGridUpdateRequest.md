# AgentGridUpdateRequest

Schema for editing an existing Flow Table's name / description.  Both fields are optional — only those present in the body are applied. The schema itself is immutable after creation: rows can be inserted, edited, and deleted, but columns cannot be added or removed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | New Flow Table name (snake_case). | [optional] 
**description** | **str** | New description. Pass an empty string to clear. | [optional] 

## Example

```python
from flowhunt.models.agent_grid_update_request import AgentGridUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentGridUpdateRequest from a JSON string
agent_grid_update_request_instance = AgentGridUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AgentGridUpdateRequest.to_json())

# convert the object into a dict
agent_grid_update_request_dict = agent_grid_update_request_instance.to_dict()
# create an instance of AgentGridUpdateRequest from a dict
agent_grid_update_request_from_dict = AgentGridUpdateRequest.from_dict(agent_grid_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


