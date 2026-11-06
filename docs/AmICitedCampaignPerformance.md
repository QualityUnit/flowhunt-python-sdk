# AmICitedCampaignPerformance

One campaign's tracked measurements beside its labelled estimates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpm_micros** | **float** |  | 
**platform_conversions** | **float** | Conversions measured and reported by the ad platform. | 
**platform_conversion_value_micros** | **int** | Conversion value measured and reported by the ad platform. | 
**attributed_orders_est** | **float** | Estimated attributed orders; never substituted for platform conversions. | 
**attributed_revenue_est_micros** | **int** | Estimated attributed revenue; never substituted for tracked value. | 
**attribution_method** | **str** |  | 
**attribution_confidence** | **str** |  | 
**cost_per_attributed_order_micros** | **float** |  | 
**estimated_roas** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_campaign_performance import AmICitedCampaignPerformance

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCampaignPerformance from a JSON string
am_i_cited_campaign_performance_instance = AmICitedCampaignPerformance.from_json(json)
# print the JSON string representation of the object
print(AmICitedCampaignPerformance.to_json())

# convert the object into a dict
am_i_cited_campaign_performance_dict = am_i_cited_campaign_performance_instance.to_dict()
# create an instance of AmICitedCampaignPerformance from a dict
am_i_cited_campaign_performance_from_dict = AmICitedCampaignPerformance.from_dict(am_i_cited_campaign_performance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


