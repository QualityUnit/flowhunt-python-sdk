# WorkspaceOverviewTotalsResponse

Serialize available current totals and comparable workspace history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organic_current** | **int** |  | [optional] 
**organic_previous** | **int** |  | [optional] 
**organic_delta_percent** | **float** |  | [optional] 
**organic_coverage_count** | **int** |  | [optional] [default to 0]
**organic_missing_domain_count** | **int** |  | [optional] [default to 0]
**organic_current_start** | **date** |  | [optional] 
**organic_current_end** | **date** |  | [optional] 
**organic_previous_start** | **date** |  | [optional] 
**organic_previous_end** | **date** |  | [optional] 
**median_ai_share_of_voice_percent** | **float** |  | [optional] 
**audit_failed_count** | **int** |  | [optional] [default to 0]
**uptime_percentage** | **float** |  | [optional] 
**uptime_eligible_checks** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.workspace_overview_totals_response import WorkspaceOverviewTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceOverviewTotalsResponse from a JSON string
workspace_overview_totals_response_instance = WorkspaceOverviewTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceOverviewTotalsResponse.to_json())

# convert the object into a dict
workspace_overview_totals_response_dict = workspace_overview_totals_response_instance.to_dict()
# create an instance of WorkspaceOverviewTotalsResponse from a dict
workspace_overview_totals_response_from_dict = WorkspaceOverviewTotalsResponse.from_dict(workspace_overview_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


