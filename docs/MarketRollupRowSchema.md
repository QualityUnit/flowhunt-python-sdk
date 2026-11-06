# MarketRollupRowSchema

One hreflang language's standing across every family in the workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** |  | 
**families** | **int** |  | 
**members** | **int** |  | 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 
**paid_clicks** | **int** |  | 
**visits** | **int** |  | 
**conversions** | **float** |  | 

## Example

```python
from flowhunt.models.market_rollup_row_schema import MarketRollupRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of MarketRollupRowSchema from a JSON string
market_rollup_row_schema_instance = MarketRollupRowSchema.from_json(json)
# print the JSON string representation of the object
print(MarketRollupRowSchema.to_json())

# convert the object into a dict
market_rollup_row_schema_dict = market_rollup_row_schema_instance.to_dict()
# create an instance of MarketRollupRowSchema from a dict
market_rollup_row_schema_from_dict = MarketRollupRowSchema.from_dict(market_rollup_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


