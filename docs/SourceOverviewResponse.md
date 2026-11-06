# SourceOverviewResponse

Serialize connection state and imported coverage for one source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**connected** | **bool** |  | 
**connection_id** | **str** |  | [optional] 
**sync_state** | **str** |  | [optional] 
**covered_from** | **date** |  | [optional] 
**covered_to** | **date** |  | [optional] 
**pending_from** | **date** |  | [optional] 
**pending_to** | **date** |  | [optional] 
**last_run_at** | **datetime** |  | [optional] 
**last_success_at** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.source_overview_response import SourceOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SourceOverviewResponse from a JSON string
source_overview_response_instance = SourceOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(SourceOverviewResponse.to_json())

# convert the object into a dict
source_overview_response_dict = source_overview_response_instance.to_dict()
# create an instance of SourceOverviewResponse from a dict
source_overview_response_from_dict = SourceOverviewResponse.from_dict(source_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


