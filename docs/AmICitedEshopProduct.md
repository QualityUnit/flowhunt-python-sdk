# AmICitedEshopProduct

One product's performance over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**sku** | **str** |  | 
**product_name** | **str** |  | 
**orders** | **int** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**product_cost_micros** | **int** | The cost of the goods that have a cost basis. Null when cost_basis is missing: nothing was mapped or assumed for this product. | 
**contribution_micros** | **int** | The revenue that has a purchase price, less that price. Sales with no purchase price are left out, so this does not cover the whole revenue (see missing_revenue_micros). Null when cost_basis is missing, because there is no cost to take it from. | 
**missing_revenue_micros** | **int** | Revenue from sales that have no purchase price. It is left out of the cost and the contribution. | 
**margin** | **float** | Contribution as a share of the revenue that has a cost, measured or estimated. Null when there is none. | 
**revenue_per_unit_micros** | **float** |  | 
**cost_basis** | **str** | measured: every line carries a mapped purchase cost or a platform cost. estimated: some lines use your assumed margin or have no cost, so the figures are partly an assumption. missing: no line has a cost, so cost, contribution and margin are not reported. | 
**list_price_micros** | **int** |  | 
**regular_price_micros** | **int** |  | 
**sale_price_micros** | **int** |  | 
**sale_starts_at** | **datetime** |  | 
**sale_ends_at** | **datetime** |  | 
**markdown** | **float** | Null unless both regular and sale prices were reported. | 
**purchase_cost_micros** | **int** |  | 
**stock_value_cost_micros** | **int** |  | 
**stock_quantity** | **float** | Null when unmatched or untracked — never rendered as zero. | 
**on_hand_quantity** | **float** | Physical stock across observed locations; null when unavailable. | 
**available_quantity** | **float** | Sellable/available stock; null when the platform omits it. | 
**inventory_location_count** | **int** |  | 
**is_listed** | **bool** | Whether a current catalogue entry could be matched to this. | 
**is_variant** | **bool** | Whether this is a size of a listed product rather than a listing of its own. It carries the product&#39;s page but not its stock or list price, which describe the listing and cover every size. | 
**sold_nothing** | **bool** |  | 
**margin_over_list** | **float** |  | 
**product_url** | **str** | The product&#39;s page on the shop; empty when it has none. | 
**category_path** | **str** | The whole catalogue path, &#39; &gt; &#39;-separated; empty when the product is shelved nowhere or no listing matched it. | 
**brand** | **str** | Empty when the catalogue records none. | 
**trend** | [**AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product import AmICitedEshopProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProduct from a JSON string
am_i_cited_eshop_product_instance = AmICitedEshopProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProduct.to_json())

# convert the object into a dict
am_i_cited_eshop_product_dict = am_i_cited_eshop_product_instance.to_dict()
# create an instance of AmICitedEshopProduct from a dict
am_i_cited_eshop_product_from_dict = AmICitedEshopProduct.from_dict(am_i_cited_eshop_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


