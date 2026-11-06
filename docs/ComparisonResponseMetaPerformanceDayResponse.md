# ComparisonResponseMetaPerformanceDayResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**MetaPerformanceDayResponse**](MetaPerformanceDayResponse.md) |  | 
**previous** | [**MetaPerformanceDayResponse**](MetaPerformanceDayResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_meta_performance_day_response import ComparisonResponseMetaPerformanceDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseMetaPerformanceDayResponse from a JSON string
comparison_response_meta_performance_day_response_instance = ComparisonResponseMetaPerformanceDayResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseMetaPerformanceDayResponse.to_json())

# convert the object into a dict
comparison_response_meta_performance_day_response_dict = comparison_response_meta_performance_day_response_instance.to_dict()
# create an instance of ComparisonResponseMetaPerformanceDayResponse from a dict
comparison_response_meta_performance_day_response_from_dict = ComparisonResponseMetaPerformanceDayResponse.from_dict(comparison_response_meta_performance_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


