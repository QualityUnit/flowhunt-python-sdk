# AmICitedEshopProductContribution

One product's contribution, its running share of revenue, and its class.  The products arrive ranked by revenue, largest first, so the share is the cumulative revenue share up to and including this product.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**sku** | **str** |  | 
**product_name** | **str** |  | 
**revenue_net_micros** | **int** |  | 
**product_cost_micros** | **int** | The cost of the goods that have a cost basis. Null when cost_basis is missing: nothing was mapped or assumed for this product. | 
**contribution_micros** | **int** | The revenue that has a purchase price, less that price. Sales with no purchase price are left out, so this does not cover the whole revenue (see missing_revenue_micros). Null when cost_basis is missing, because there is no cost to take it from. | 
**missing_revenue_micros** | **int** | Revenue from sales that have no purchase price. It is left out of the cost and the contribution. | 
**cost_basis** | **str** | measured: every line carries a mapped purchase cost or a platform cost. estimated: some lines use your assumed margin or have no cost, so the figures are partly an assumption. missing: no line has a cost, so cost and contribution are not reported. | 
**revenue_share** | **float** | This product&#39;s share of the revenue of the ranked set, as a fraction. Null only when total revenue is zero or negative -- there is no positive total to be a share of. | 
**cumulative_revenue_share** | **float** | Cumulative share of revenue up to and including this product. Null only when total revenue is zero or negative -- there is no positive total to be a share of. | 
**abc_class** | [**AbcClass**](AbcClass.md) | A for the products that make the first 80% of revenue (the product that crosses 80% is A), B for the next 15%, C for the last 5%. Null only when total revenue is zero or negative. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_contribution import AmICitedEshopProductContribution

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductContribution from a JSON string
am_i_cited_eshop_product_contribution_instance = AmICitedEshopProductContribution.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductContribution.to_json())

# convert the object into a dict
am_i_cited_eshop_product_contribution_dict = am_i_cited_eshop_product_contribution_instance.to_dict()
# create an instance of AmICitedEshopProductContribution from a dict
am_i_cited_eshop_product_contribution_from_dict = AmICitedEshopProductContribution.from_dict(am_i_cited_eshop_product_contribution_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


