# AmICitedEshopCostMixResponse

The cost-mix group: the ladder, its daily trend, and the basket distribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ladder** | [**AmICitedContributionLadder**](AmICitedContributionLadder.md) |  | 
**days** | [**List[AmICitedDailyCostMix]**](AmICitedDailyCostMix.md) |  | 
**revenue_trailing** | **List[float]** |  | 
**cm2_trailing** | **List[float]** |  | 
**profit_trailing** | **List[float]** |  | 
**corridor** | [**List[AmICitedMarginCorridorPoint]**](AmICitedMarginCorridorPoint.md) |  | 
**revenue_buckets** | [**List[AmICitedRevenueBucket]**](AmICitedRevenueBucket.md) |  | 
**item_count_buckets** | [**List[AmICitedItemCountBucket]**](AmICitedItemCountBucket.md) |  | 
**currency_code** | **str** |  | 
**ad_platform_costs** | [**List[AmICitedAdPlatformCost]**](AmICitedAdPlatformCost.md) |  | 
**ad_platform_costs_reconcile** | **bool** | Whether platform spend sums to the merged ad spend total. | 
**marketing_channel_costs** | [**List[AmICitedMarketingChannelCost]**](AmICitedMarketingChannelCost.md) | Custom marketing channels (influencers, Heureka, ...), largest first. | [optional] 
**trailing_window_days** | **int** | Shown in the UI, so the smoothing window is stated rather than implied. | 
**cost_comparison** | [**List[AmICitedCostComparison]**](AmICitedCostComparison.md) | Each cost line against the comparison window. Empty when no comparison window was requested. | [optional] 
**fastest_growing_component** | **str** | The cost line that grew by the most money, or null when none grew. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cost_mix_response import AmICitedEshopCostMixResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCostMixResponse from a JSON string
am_i_cited_eshop_cost_mix_response_instance = AmICitedEshopCostMixResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCostMixResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_cost_mix_response_dict = am_i_cited_eshop_cost_mix_response_instance.to_dict()
# create an instance of AmICitedEshopCostMixResponse from a dict
am_i_cited_eshop_cost_mix_response_from_dict = AmICitedEshopCostMixResponse.from_dict(am_i_cited_eshop_cost_mix_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


