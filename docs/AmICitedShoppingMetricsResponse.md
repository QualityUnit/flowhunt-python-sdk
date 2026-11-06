# AmICitedShoppingMetricsResponse

The Shopping report for one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**totals** | [**AmICitedShoppingTotals**](AmICitedShoppingTotals.md) |  | 
**previous** | [**AmICitedShoppingTotals**](AmICitedShoppingTotals.md) |  | 
**per_day** | [**List[AmICitedShoppingDay]**](AmICitedShoppingDay.md) |  | 
**products** | [**List[AmICitedShoppingProduct]**](AmICitedShoppingProduct.md) |  | 
**sellers** | [**List[AmICitedShoppingSeller]**](AmICitedShoppingSeller.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_shopping_metrics_response import AmICitedShoppingMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShoppingMetricsResponse from a JSON string
am_i_cited_shopping_metrics_response_instance = AmICitedShoppingMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedShoppingMetricsResponse.to_json())

# convert the object into a dict
am_i_cited_shopping_metrics_response_dict = am_i_cited_shopping_metrics_response_instance.to_dict()
# create an instance of AmICitedShoppingMetricsResponse from a dict
am_i_cited_shopping_metrics_response_from_dict = AmICitedShoppingMetricsResponse.from_dict(am_i_cited_shopping_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


