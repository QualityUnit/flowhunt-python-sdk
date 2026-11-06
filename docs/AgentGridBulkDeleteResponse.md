# AgentGridBulkDeleteResponse

Schema for bulk-delete response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted_count** | **int** | Number of rows deleted from the table. | 

## Example

```python
from flowhunt.models.agent_grid_bulk_delete_response import AgentGridBulkDeleteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgentGridBulkDeleteResponse from a JSON string
agent_grid_bulk_delete_response_instance = AgentGridBulkDeleteResponse.from_json(json)
# print the JSON string representation of the object
print(AgentGridBulkDeleteResponse.to_json())

# convert the object into a dict
agent_grid_bulk_delete_response_dict = agent_grid_bulk_delete_response_instance.to_dict()
# create an instance of AgentGridBulkDeleteResponse from a dict
agent_grid_bulk_delete_response_from_dict = AgentGridBulkDeleteResponse.from_dict(agent_grid_bulk_delete_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


