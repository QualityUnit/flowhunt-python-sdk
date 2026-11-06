# ComparisonResponseProfitTrueDayResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**ProfitTrueDayResponse**](ProfitTrueDayResponse.md) |  | 
**previous** | [**ProfitTrueDayResponse**](ProfitTrueDayResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_profit_true_day_response import ComparisonResponseProfitTrueDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseProfitTrueDayResponse from a JSON string
comparison_response_profit_true_day_response_instance = ComparisonResponseProfitTrueDayResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseProfitTrueDayResponse.to_json())

# convert the object into a dict
comparison_response_profit_true_day_response_dict = comparison_response_profit_true_day_response_instance.to_dict()
# create an instance of ComparisonResponseProfitTrueDayResponse from a dict
comparison_response_profit_true_day_response_from_dict = ComparisonResponseProfitTrueDayResponse.from_dict(comparison_response_profit_true_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


