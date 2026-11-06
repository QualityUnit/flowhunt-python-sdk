# MetaPerformanceResponse

Carry daily Meta performance and optional window comparisons.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**days** | [**List[MetaPerformanceDayResponse]**](MetaPerformanceDayResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**day_comparisons** | [**List[ComparisonResponseMetaPerformanceDayResponse]**](ComparisonResponseMetaPerformanceDayResponse.md) |  | [optional] 
**per_day_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.meta_performance_response import MetaPerformanceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaPerformanceResponse from a JSON string
meta_performance_response_instance = MetaPerformanceResponse.from_json(json)
# print the JSON string representation of the object
print(MetaPerformanceResponse.to_json())

# convert the object into a dict
meta_performance_response_dict = meta_performance_response_instance.to_dict()
# create an instance of MetaPerformanceResponse from a dict
meta_performance_response_from_dict = MetaPerformanceResponse.from_dict(meta_performance_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


