# MarketRollupResponse

Traffic by hreflang language across the workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | [**List[MarketRollupRowSchema]**](MarketRollupRowSchema.md) |  | 
**total** | **int** |  | 
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | 
**comparison_date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [optional] 
**comparison_rows** | [**List[MarketRollupRowSchema]**](MarketRollupRowSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.market_rollup_response import MarketRollupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MarketRollupResponse from a JSON string
market_rollup_response_instance = MarketRollupResponse.from_json(json)
# print the JSON string representation of the object
print(MarketRollupResponse.to_json())

# convert the object into a dict
market_rollup_response_dict = market_rollup_response_instance.to_dict()
# create an instance of MarketRollupResponse from a dict
market_rollup_response_from_dict = MarketRollupResponse.from_dict(market_rollup_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


