# ComparisonResponseSaturationDayResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**SaturationDayResponse**](SaturationDayResponse.md) |  | 
**previous** | [**SaturationDayResponse**](SaturationDayResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_saturation_day_response import ComparisonResponseSaturationDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseSaturationDayResponse from a JSON string
comparison_response_saturation_day_response_instance = ComparisonResponseSaturationDayResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseSaturationDayResponse.to_json())

# convert the object into a dict
comparison_response_saturation_day_response_dict = comparison_response_saturation_day_response_instance.to_dict()
# create an instance of ComparisonResponseSaturationDayResponse from a dict
comparison_response_saturation_day_response_from_dict = ComparisonResponseSaturationDayResponse.from_dict(comparison_response_saturation_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


