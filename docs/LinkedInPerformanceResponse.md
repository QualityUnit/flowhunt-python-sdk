# LinkedInPerformanceResponse

Carry availability, filters and comparisons for daily performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**days** | [**List[LinkedInPerformanceDayResponse]**](LinkedInPerformanceDayResponse.md) |  | 
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**day_comparisons** | [**List[ComparisonResponseLinkedInPerformanceDayResponse]**](ComparisonResponseLinkedInPerformanceDayResponse.md) |  | [optional] 
**per_day_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_performance_response import LinkedInPerformanceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInPerformanceResponse from a JSON string
linked_in_performance_response_instance = LinkedInPerformanceResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInPerformanceResponse.to_json())

# convert the object into a dict
linked_in_performance_response_dict = linked_in_performance_response_instance.to_dict()
# create an instance of LinkedInPerformanceResponse from a dict
linked_in_performance_response_from_dict = LinkedInPerformanceResponse.from_dict(linked_in_performance_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


