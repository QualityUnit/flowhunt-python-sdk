# ComparisonResponseAdsetEfficiencyItemResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AdsetEfficiencyItemResponse**](AdsetEfficiencyItemResponse.md) |  | 
**previous** | [**AdsetEfficiencyItemResponse**](AdsetEfficiencyItemResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_adset_efficiency_item_response import ComparisonResponseAdsetEfficiencyItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseAdsetEfficiencyItemResponse from a JSON string
comparison_response_adset_efficiency_item_response_instance = ComparisonResponseAdsetEfficiencyItemResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseAdsetEfficiencyItemResponse.to_json())

# convert the object into a dict
comparison_response_adset_efficiency_item_response_dict = comparison_response_adset_efficiency_item_response_instance.to_dict()
# create an instance of ComparisonResponseAdsetEfficiencyItemResponse from a dict
comparison_response_adset_efficiency_item_response_from_dict = ComparisonResponseAdsetEfficiencyItemResponse.from_dict(comparison_response_adset_efficiency_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


