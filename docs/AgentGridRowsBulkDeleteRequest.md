# AgentGridRowsBulkDeleteRequest

Schema for deleting rows in bulk from an agent grid.  Accepts either an explicit ``row_ids`` list (for checkbox-style selection) or the same per-column filter contract used for searching rows. Exactly one of the two must be provided.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**row_ids** | **List[str]** | Explicit list of &#x60;&#x60;_row_id&#x60;&#x60; values to delete. Mutually exclusive with &#x60;&#x60;filters&#x60;&#x60;. Must be a non-empty list when provided. | [optional] 
**filters** | [**Dict[str, FiltersValue]**](FiltersValue.md) | Per-column filters keyed by field name (same contract as the search endpoint). The server processes at most a fixed number of matched rows per call; if the filter matches more, the surplus rows remain and the client may re-issue. | [optional] 

## Example

```python
from flowhunt.models.agent_grid_rows_bulk_delete_request import AgentGridRowsBulkDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentGridRowsBulkDeleteRequest from a JSON string
agent_grid_rows_bulk_delete_request_instance = AgentGridRowsBulkDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(AgentGridRowsBulkDeleteRequest.to_json())

# convert the object into a dict
agent_grid_rows_bulk_delete_request_dict = agent_grid_rows_bulk_delete_request_instance.to_dict()
# create an instance of AgentGridRowsBulkDeleteRequest from a dict
agent_grid_rows_bulk_delete_request_from_dict = AgentGridRowsBulkDeleteRequest.from_dict(agent_grid_rows_bulk_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


