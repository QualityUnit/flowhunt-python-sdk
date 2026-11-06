# AmICitedEshopProductTrendItem

A compact classified trend used by the report's trend panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**trend** | [**AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_trend_item import AmICitedEshopProductTrendItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductTrendItem from a JSON string
am_i_cited_eshop_product_trend_item_instance = AmICitedEshopProductTrendItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductTrendItem.to_json())

# convert the object into a dict
am_i_cited_eshop_product_trend_item_dict = am_i_cited_eshop_product_trend_item_instance.to_dict()
# create an instance of AmICitedEshopProductTrendItem from a dict
am_i_cited_eshop_product_trend_item_from_dict = AmICitedEshopProductTrendItem.from_dict(am_i_cited_eshop_product_trend_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


