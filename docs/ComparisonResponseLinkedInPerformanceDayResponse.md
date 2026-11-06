# ComparisonResponseLinkedInPerformanceDayResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**LinkedInPerformanceDayResponse**](LinkedInPerformanceDayResponse.md) |  | 
**previous** | [**LinkedInPerformanceDayResponse**](LinkedInPerformanceDayResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_linked_in_performance_day_response import ComparisonResponseLinkedInPerformanceDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseLinkedInPerformanceDayResponse from a JSON string
comparison_response_linked_in_performance_day_response_instance = ComparisonResponseLinkedInPerformanceDayResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseLinkedInPerformanceDayResponse.to_json())

# convert the object into a dict
comparison_response_linked_in_performance_day_response_dict = comparison_response_linked_in_performance_day_response_instance.to_dict()
# create an instance of ComparisonResponseLinkedInPerformanceDayResponse from a dict
comparison_response_linked_in_performance_day_response_from_dict = ComparisonResponseLinkedInPerformanceDayResponse.from_dict(comparison_response_linked_in_performance_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


