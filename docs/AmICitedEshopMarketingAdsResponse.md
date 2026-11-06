# AmICitedEshopMarketingAdsResponse

The complete measured marketing and advertising report group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_trend** | [**List[AmICitedAdDeliveryPoint]**](AmICitedAdDeliveryPoint.md) |  | 
**efficiency_trend** | [**List[AmICitedAdEfficiencyPoint]**](AmICitedAdEfficiencyPoint.md) |  | 
**daily_cpo_roas** | [**List[AmICitedAdPeriodPerformance]**](AmICitedAdPeriodPerformance.md) |  | 
**weekly_cpo_roas** | [**List[AmICitedAdPeriodPerformance]**](AmICitedAdPeriodPerformance.md) |  | 
**campaign_performance** | [**List[AmICitedCampaignPerformance]**](AmICitedCampaignPerformance.md) |  | 
**campaign_spend_mix** | [**List[AmICitedCampaignSpendShare]**](AmICitedCampaignSpendShare.md) |  | 
**hourly_ads_vs_orders** | [**List[AmICitedHourlyAdsOrders]**](AmICitedHourlyAdsOrders.md) |  | 
**weekday_effectiveness** | [**List[AmICitedWeekdayEffectiveness]**](AmICitedWeekdayEffectiveness.md) |  | 
**spend_buckets** | [**List[AmICitedSpendBucketEffectiveness]**](AmICitedSpendBucketEffectiveness.md) |  | 
**spend_reconciliation** | [**List[AmICitedSpendReconciliation]**](AmICitedSpendReconciliation.md) |  | 
**connected_ad_platforms** | **List[str]** |  | 
**missing_ad_platforms** | **List[str]** |  | 
**has_ad_data** | **bool** | Derived from connected ad platforms, not from whether rows exist. | 
**currency_code** | **str** |  | 
**spend_by_source** | [**List[AmICitedMarketingSpendSourceDay]**](AmICitedMarketingSpendSourceDay.md) | Daily spend from ad platforms, custom channels and unassigned costs. Imported channel rows replace linked costs on their dates. Absent delivery observations are null, never measured zeros. | [optional] 
**ad_impact_verdict** | [**AmICitedAdImpactVerdict**](AmICitedAdImpactVerdict.md) |  | 
**incrementality_comparison** | [**AmICitedIncrementalityComparison**](AmICitedIncrementalityComparison.md) |  | 
**attribution_qa** | [**AmICitedAttributionQa**](AmICitedAttributionQa.md) |  | 
**ads_correlations** | [**AmICitedAdsCorrelations**](AmICitedAdsCorrelations.md) |  | 
**downtime** | [**AmICitedDowntime**](AmICitedDowntime.md) | Site downtime in the window and the estimated ad spend that ran during it. | [optional] 
**window_totals** | [**AmICitedComparisonDictStrUnionIntFloatNoneType**](AmICitedComparisonDictStrUnionIntFloatNoneType.md) |  | [optional] 
**delivery_trend_comparisons** | [**List[AmICitedComparisonAmICitedAdDeliveryPoint]**](AmICitedComparisonAmICitedAdDeliveryPoint.md) |  | [optional] 
**efficiency_trend_comparisons** | [**List[AmICitedComparisonAmICitedAdEfficiencyPoint]**](AmICitedComparisonAmICitedAdEfficiencyPoint.md) |  | [optional] 
**daily_cpo_roas_comparisons** | [**List[AmICitedComparisonAmICitedAdPeriodPerformance]**](AmICitedComparisonAmICitedAdPeriodPerformance.md) |  | [optional] 
**weekly_cpo_roas_comparisons** | [**List[AmICitedComparisonAmICitedAdPeriodPerformance]**](AmICitedComparisonAmICitedAdPeriodPerformance.md) |  | [optional] 
**campaign_performance_comparisons** | [**List[AmICitedComparisonAmICitedCampaignPerformance]**](AmICitedComparisonAmICitedCampaignPerformance.md) |  | [optional] 
**campaign_spend_mix_comparisons** | [**List[AmICitedComparisonAmICitedCampaignSpendShare]**](AmICitedComparisonAmICitedCampaignSpendShare.md) |  | [optional] 
**hourly_ads_vs_orders_comparisons** | [**List[AmICitedComparisonAmICitedHourlyAdsOrders]**](AmICitedComparisonAmICitedHourlyAdsOrders.md) |  | [optional] 
**weekday_effectiveness_comparisons** | [**List[AmICitedComparisonAmICitedWeekdayEffectiveness]**](AmICitedComparisonAmICitedWeekdayEffectiveness.md) |  | [optional] 
**spend_bucket_comparisons** | [**List[AmICitedComparisonAmICitedSpendBucketEffectiveness]**](AmICitedComparisonAmICitedSpendBucketEffectiveness.md) |  | [optional] 
**spend_reconciliation_comparisons** | [**List[AmICitedComparisonAmICitedSpendReconciliation]**](AmICitedComparisonAmICitedSpendReconciliation.md) |  | [optional] 
**per_date_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_marketing_ads_response import AmICitedEshopMarketingAdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMarketingAdsResponse from a JSON string
am_i_cited_eshop_marketing_ads_response_instance = AmICitedEshopMarketingAdsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMarketingAdsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_marketing_ads_response_dict = am_i_cited_eshop_marketing_ads_response_instance.to_dict()
# create an instance of AmICitedEshopMarketingAdsResponse from a dict
am_i_cited_eshop_marketing_ads_response_from_dict = AmICitedEshopMarketingAdsResponse.from_dict(am_i_cited_eshop_marketing_ads_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


