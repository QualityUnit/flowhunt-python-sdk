# ProfitTrueRoasResponse

Carry currency and availability with daily profit-based returns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**days** | [**List[ProfitTrueDayResponse]**](ProfitTrueDayResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**day_comparisons** | [**List[ComparisonResponseProfitTrueDayResponse]**](ComparisonResponseProfitTrueDayResponse.md) |  | [optional] 
**per_day_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.profit_true_roas_response import ProfitTrueRoasResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProfitTrueRoasResponse from a JSON string
profit_true_roas_response_instance = ProfitTrueRoasResponse.from_json(json)
# print the JSON string representation of the object
print(ProfitTrueRoasResponse.to_json())

# convert the object into a dict
profit_true_roas_response_dict = profit_true_roas_response_instance.to_dict()
# create an instance of ProfitTrueRoasResponse from a dict
profit_true_roas_response_from_dict = ProfitTrueRoasResponse.from_dict(profit_true_roas_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


