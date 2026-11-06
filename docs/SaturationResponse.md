# SaturationResponse

Carry currency and availability with daily saturation signals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**days** | [**List[SaturationDayResponse]**](SaturationDayResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**day_comparisons** | [**List[ComparisonResponseSaturationDayResponse]**](ComparisonResponseSaturationDayResponse.md) |  | [optional] 
**per_day_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.saturation_response import SaturationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SaturationResponse from a JSON string
saturation_response_instance = SaturationResponse.from_json(json)
# print the JSON string representation of the object
print(SaturationResponse.to_json())

# convert the object into a dict
saturation_response_dict = saturation_response_instance.to_dict()
# create an instance of SaturationResponse from a dict
saturation_response_from_dict = SaturationResponse.from_dict(saturation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


