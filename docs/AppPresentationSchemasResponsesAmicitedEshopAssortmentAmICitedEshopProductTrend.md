# AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend

One product's revenue in each half of the window, and its direction.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**sku** | **str** |  | 
**product_name** | **str** |  | 
**first_half_revenue_micros** | **int** |  | 
**second_half_revenue_micros** | **int** |  | 
**change_micros** | **int** |  | 
**change_ratio** | **float** | Null when the first half had no revenue -- see &#x60;direction&#x60;. | 
**direction** | [**TrendDirection**](TrendDirection.md) |  | 

## Example

```python
from flowhunt.models.app_presentation_schemas_responses_amicited_eshop_assortment_am_i_cited_eshop_product_trend import AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend

# TODO update the JSON string below
json = "{}"
# create an instance of AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend from a JSON string
app_presentation_schemas_responses_amicited_eshop_assortment_am_i_cited_eshop_product_trend_instance = AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.from_json(json)
# print the JSON string representation of the object
print(AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.to_json())

# convert the object into a dict
app_presentation_schemas_responses_amicited_eshop_assortment_am_i_cited_eshop_product_trend_dict = app_presentation_schemas_responses_amicited_eshop_assortment_am_i_cited_eshop_product_trend_instance.to_dict()
# create an instance of AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend from a dict
app_presentation_schemas_responses_amicited_eshop_assortment_am_i_cited_eshop_product_trend_from_dict = AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.from_dict(app_presentation_schemas_responses_amicited_eshop_assortment_am_i_cited_eshop_product_trend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


