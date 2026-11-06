# AmICitedDailyCostMix

One day's cost components and the ratios formed from them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**orders** | **int** |  | 
**realized_orders** | **int** |  | 
**units** | **float** |  | 
**item_lines** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**discount_micros** | **int** |  | 
**refund_net_micros** | **int** |  | 
**refund_fulfillment_cost_micros** | **int** |  | 
**product_cost_micros** | **int** |  | 
**packaging_cost_micros** | **int** |  | 
**shipping_net_cost_micros** | **int** |  | 
**payment_fee_micros** | **int** |  | 
**ad_spend_micros** | **int** |  | 
**fixed_overhead_micros** | **int** |  | 
**custom_cost_micros** | **int** |  | 
**total_cost_micros** | **int** |  | 
**cm1_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**cm3_micros** | **int** |  | 
**company_profit_micros** | **int** |  | 
**cost_covered_revenue_micros** | **int** |  | 
**cost_estimated_revenue_micros** | **int** |  | 
**cost_missing_revenue_micros** | **int** |  | 
**ad_platform_breakdown** | [**List[AmICitedAdPlatformCost]**](AmICitedAdPlatformCost.md) |  | 
**cm1_margin** | **float** |  | 
**cm2_margin** | **float** |  | 
**contribution_per_order** | **float** | CM2 spread over the orders that earned it. Null with no realized orders. | 
**items_per_order** | **float** |  | 
**units_per_order** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_daily_cost_mix import AmICitedDailyCostMix

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDailyCostMix from a JSON string
am_i_cited_daily_cost_mix_instance = AmICitedDailyCostMix.from_json(json)
# print the JSON string representation of the object
print(AmICitedDailyCostMix.to_json())

# convert the object into a dict
am_i_cited_daily_cost_mix_dict = am_i_cited_daily_cost_mix_instance.to_dict()
# create an instance of AmICitedDailyCostMix from a dict
am_i_cited_daily_cost_mix_from_dict = AmICitedDailyCostMix.from_dict(am_i_cited_daily_cost_mix_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


