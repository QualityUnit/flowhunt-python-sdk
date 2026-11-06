# ComparisonResponseAttributionRealityDayResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AttributionRealityDayResponse**](AttributionRealityDayResponse.md) |  | 
**previous** | [**AttributionRealityDayResponse**](AttributionRealityDayResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_attribution_reality_day_response import ComparisonResponseAttributionRealityDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseAttributionRealityDayResponse from a JSON string
comparison_response_attribution_reality_day_response_instance = ComparisonResponseAttributionRealityDayResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseAttributionRealityDayResponse.to_json())

# convert the object into a dict
comparison_response_attribution_reality_day_response_dict = comparison_response_attribution_reality_day_response_instance.to_dict()
# create an instance of ComparisonResponseAttributionRealityDayResponse from a dict
comparison_response_attribution_reality_day_response_from_dict = ComparisonResponseAttributionRealityDayResponse.from_dict(comparison_response_attribution_reality_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


