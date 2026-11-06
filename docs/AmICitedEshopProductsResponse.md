# AmICitedEshopProductsResponse

A bounded product page with global catalogue and filtered context.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | [**List[AmICitedEshopProduct]**](AmICitedEshopProduct.md) |  | 
**total** | **int** |  | 
**filtered_total** | **int** |  | 
**offset** | **int** |  | 
**page_size** | **int** |  | 
**measured_products** | **int** |  | 
**estimated_products** | **int** |  | 
**unsold_products** | **int** |  | 
**categories** | **List[str]** |  | 
**brands** | **List[str]** |  | 
**chart_products** | [**List[AmICitedEshopProduct]**](AmICitedEshopProduct.md) |  | 
**revenue_leaders** | [**List[AmICitedEshopProduct]**](AmICitedEshopProduct.md) |  | 
**units_leaders** | [**List[AmICitedEshopProduct]**](AmICitedEshopProduct.md) |  | 
**trend_products** | [**List[AmICitedEshopProductTrendItem]**](AmICitedEshopProductTrendItem.md) |  | 
**trend_summary** | [**AmICitedEshopProductTrendSummary**](AmICitedEshopProductTrendSummary.md) |  | 
**currency_code** | **str** |  | 
**matched_to_catalogue** | **int** | How many rows carry stock and list price. The rest could not be matched, which is not the same as having no stock. | 
**variants_of_listed** | **int** | How many rows are a size of a listed product: they link to its page, and its stock and price stay on the listing. | 
**inventory_coverage** | [**AmICitedEshopProductFactCoverage**](AmICitedEshopProductFactCoverage.md) |  | 
**cost_coverage** | [**AmICitedEshopProductFactCoverage**](AmICitedEshopProductFactCoverage.md) |  | 
**price_coverage** | [**AmICitedEshopProductFactCoverage**](AmICitedEshopProductFactCoverage.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_products_response import AmICitedEshopProductsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductsResponse from a JSON string
am_i_cited_eshop_products_response_instance = AmICitedEshopProductsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_products_response_dict = am_i_cited_eshop_products_response_instance.to_dict()
# create an instance of AmICitedEshopProductsResponse from a dict
am_i_cited_eshop_products_response_from_dict = AmICitedEshopProductsResponse.from_dict(am_i_cited_eshop_products_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


