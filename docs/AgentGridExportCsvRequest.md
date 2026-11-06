# AgentGridExportCsvRequest

Schema for exporting rows of an agent grid as CSV.  Body-only counterpart to ``AgentGridSearchRequest`` — same ``filters`` discriminated-union shape so the UI can hand the same object to both search and export. ``query`` is intentionally absent: the grid preview UI exposes column filters only, and embedding a free-text search in a download URL invites encoding edge cases that a JSON body sidesteps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filters** | [**Dict[str, FiltersValue]**](FiltersValue.md) | Per-column filters keyed by field name. Same discriminated-union shape as &#x60;&#x60;AgentGridSearchRequest.filters&#x60;&#x60;. | [optional] 

## Example

```python
from flowhunt.models.agent_grid_export_csv_request import AgentGridExportCsvRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgentGridExportCsvRequest from a JSON string
agent_grid_export_csv_request_instance = AgentGridExportCsvRequest.from_json(json)
# print the JSON string representation of the object
print(AgentGridExportCsvRequest.to_json())

# convert the object into a dict
agent_grid_export_csv_request_dict = agent_grid_export_csv_request_instance.to_dict()
# create an instance of AgentGridExportCsvRequest from a dict
agent_grid_export_csv_request_from_dict = AgentGridExportCsvRequest.from_dict(agent_grid_export_csv_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


