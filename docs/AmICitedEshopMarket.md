# AmICitedEshopMarket

One market's totals, with its ratios withheld when too small to trust.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**city** | **str** |  | 
**orders** | **int** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**revenue_gross_micros** | **int** |  | 
**discount_micros** | **int** |  | 
**shipping_charged_micros** | **int** |  | 
**payment_fee_micros** | **int** |  | 
**product_cost_micros** | **int** |  | 
**packaging_cost_micros** | **int** |  | 
**shipping_net_cost_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**has_confidence** | **bool** | Whether the market has enough orders for its ratios to mean anything. | 
**aov_micros** | **float** |  | 
**contribution_margin** | **float** | Null below the order threshold: a number is read as a number. | 
**cost_per_order_micros** | **float** |  | 
**latitude** | **float** | Where a map marks this city; null for a country, and for a city the gazetteer does not hold. | [optional] 
**longitude** | **float** |  | [optional] 
**region** | **str** | The region the shop wrote, on region rows only; city is empty there. | [optional] 
**organic_clicks** | **int** | Search Console web clicks from this country over the window, on country rows only. Null when Search Console is not connected or the shop&#39;s country value is not an ISO code it reports. Read from the warehouse mart, so it can differ slightly from the Search Console report, which clamps its window to completed coverage. | [optional] 
**organic_impressions** | **int** | Search Console web impressions from this country; null as organic_clicks. | [optional] 
**organic_average_position** | **float** | Impression-weighted average Search Console position; null as organic_clicks. | [optional] 
**organic_only** | **bool** | A country with Search Console demand and no orders in the window, listed as a potential market. Not counted in the confidence summary. | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_eshop_market import AmICitedEshopMarket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMarket from a JSON string
am_i_cited_eshop_market_instance = AmICitedEshopMarket.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMarket.to_json())

# convert the object into a dict
am_i_cited_eshop_market_dict = am_i_cited_eshop_market_instance.to_dict()
# create an instance of AmICitedEshopMarket from a dict
am_i_cited_eshop_market_from_dict = AmICitedEshopMarket.from_dict(am_i_cited_eshop_market_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


