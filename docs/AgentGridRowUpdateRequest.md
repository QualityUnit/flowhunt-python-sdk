# AgentGridRowUpdateRequest

Schema for partially updating a row's cells.  Only the keys in ``data`` are touched; other fields on the row stay as-is. Unique-key fields are rejected upstream — the document _id is derived from them at insert time, so they can't be changed in place.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **Dict[str, object]** | Partial row data; only included fields are written. | 

## Example

```python
from flowhunt.models.agent_grid_row_update_request import AgentGridRowUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentGridRowUpdateRequest from a JSON string
agent_grid_row_update_request_instance = AgentGridRowUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AgentGridRowUpdateRequest.to_json())

# convert the object into a dict
agent_grid_row_update_request_dict = agent_grid_row_update_request_instance.to_dict()
# create an instance of AgentGridRowUpdateRequest from a dict
agent_grid_row_update_request_from_dict = AgentGridRowUpdateRequest.from_dict(agent_grid_row_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


