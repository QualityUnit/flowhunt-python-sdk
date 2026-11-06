# OrganicOverviewResponse

Serialize organic values together with comparison coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**current** | **int** |  | [optional] 
**previous** | **int** |  | [optional] 
**delta_percent** | **float** |  | [optional] 
**current_start** | **date** |  | [optional] 
**current_end** | **date** |  | [optional] 
**previous_start** | **date** |  | [optional] 
**previous_end** | **date** |  | [optional] 
**coverage_days_current** | **int** |  | [optional] [default to 0]
**coverage_days_previous** | **int** |  | [optional] [default to 0]
**series** | [**List[DailyValueResponse]**](DailyValueResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.organic_overview_response import OrganicOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OrganicOverviewResponse from a JSON string
organic_overview_response_instance = OrganicOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(OrganicOverviewResponse.to_json())

# convert the object into a dict
organic_overview_response_dict = organic_overview_response_instance.to_dict()
# create an instance of OrganicOverviewResponse from a dict
organic_overview_response_from_dict = OrganicOverviewResponse.from_dict(organic_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


