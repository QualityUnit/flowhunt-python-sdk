# LosingPagesOverviewResponse

Serialize ranked page losses over a proven comparison window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**current_start** | **date** |  | [optional] 
**current_end** | **date** |  | [optional] 
**previous_start** | **date** |  | [optional] 
**previous_end** | **date** |  | [optional] 
**items** | [**List[LosingPageOverviewResponse]**](LosingPageOverviewResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.losing_pages_overview_response import LosingPagesOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LosingPagesOverviewResponse from a JSON string
losing_pages_overview_response_instance = LosingPagesOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(LosingPagesOverviewResponse.to_json())

# convert the object into a dict
losing_pages_overview_response_dict = losing_pages_overview_response_instance.to_dict()
# create an instance of LosingPagesOverviewResponse from a dict
losing_pages_overview_response_from_dict = LosingPagesOverviewResponse.from_dict(losing_pages_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


