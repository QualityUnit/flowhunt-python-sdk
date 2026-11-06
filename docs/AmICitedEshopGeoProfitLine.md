# AmICitedEshopGeoProfitLine

One market's profitability, with its ratios withheld when too small to trust.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**city** | **str** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**has_confidence** | **bool** | Whether the market has enough orders for its ratios to mean anything. | 
**contribution_margin** | **float** | Null below the order threshold: a number is read as a number. | 
**contribution_per_order_micros** | **float** |  | 
**latitude** | **float** | Where a map marks this city; null for a country, and for a city the gazetteer does not hold. | [optional] 
**longitude** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_geo_profit_line import AmICitedEshopGeoProfitLine

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopGeoProfitLine from a JSON string
am_i_cited_eshop_geo_profit_line_instance = AmICitedEshopGeoProfitLine.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopGeoProfitLine.to_json())

# convert the object into a dict
am_i_cited_eshop_geo_profit_line_dict = am_i_cited_eshop_geo_profit_line_instance.to_dict()
# create an instance of AmICitedEshopGeoProfitLine from a dict
am_i_cited_eshop_geo_profit_line_from_dict = AmICitedEshopGeoProfitLine.from_dict(am_i_cited_eshop_geo_profit_line_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


