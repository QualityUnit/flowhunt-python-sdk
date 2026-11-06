# AttributionRealityResponse

Carry currency and availability with the daily attribution comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**days** | [**List[AttributionRealityDayResponse]**](AttributionRealityDayResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**day_comparisons** | [**List[ComparisonResponseAttributionRealityDayResponse]**](ComparisonResponseAttributionRealityDayResponse.md) |  | [optional] 
**per_day_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.attribution_reality_response import AttributionRealityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AttributionRealityResponse from a JSON string
attribution_reality_response_instance = AttributionRealityResponse.from_json(json)
# print the JSON string representation of the object
print(AttributionRealityResponse.to_json())

# convert the object into a dict
attribution_reality_response_dict = attribution_reality_response_instance.to_dict()
# create an instance of AttributionRealityResponse from a dict
attribution_reality_response_from_dict = AttributionRealityResponse.from_dict(attribution_reality_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


