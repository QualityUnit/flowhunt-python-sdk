# AdsetEfficiencyResponse

State the realized-order basis and currency for ranked ad sets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**realized_order_basis** | **str** |  | 
**items** | [**List[AdsetEfficiencyItemResponse]**](AdsetEfficiencyItemResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**item_comparisons** | [**List[ComparisonResponseAdsetEfficiencyItemResponse]**](ComparisonResponseAdsetEfficiencyItemResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.adset_efficiency_response import AdsetEfficiencyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AdsetEfficiencyResponse from a JSON string
adset_efficiency_response_instance = AdsetEfficiencyResponse.from_json(json)
# print the JSON string representation of the object
print(AdsetEfficiencyResponse.to_json())

# convert the object into a dict
adset_efficiency_response_dict = adset_efficiency_response_instance.to_dict()
# create an instance of AdsetEfficiencyResponse from a dict
adset_efficiency_response_from_dict = AdsetEfficiencyResponse.from_dict(adset_efficiency_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


