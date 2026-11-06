# AmICitedWorkspaceOverviewResponse

One whole-workspace response; `items` is the MCP pageable subject.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[WorkspaceOverviewItemResponse]**](WorkspaceOverviewItemResponse.md) |  | 
**generated_at** | **datetime** |  | 
**total_domains** | **int** |  | 
**attention_domain_count** | **int** |  | 
**attention_complete** | **bool** |  | 
**period** | [**WorkspaceOverviewPeriod**](WorkspaceOverviewPeriod.md) |  | 
**totals** | [**WorkspaceOverviewTotalsResponse**](WorkspaceOverviewTotalsResponse.md) |  | 
**components** | [**Dict[str, ComponentAvailability]**](ComponentAvailability.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_workspace_overview_response import AmICitedWorkspaceOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWorkspaceOverviewResponse from a JSON string
am_i_cited_workspace_overview_response_instance = AmICitedWorkspaceOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWorkspaceOverviewResponse.to_json())

# convert the object into a dict
am_i_cited_workspace_overview_response_dict = am_i_cited_workspace_overview_response_instance.to_dict()
# create an instance of AmICitedWorkspaceOverviewResponse from a dict
am_i_cited_workspace_overview_response_from_dict = AmICitedWorkspaceOverviewResponse.from_dict(am_i_cited_workspace_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


