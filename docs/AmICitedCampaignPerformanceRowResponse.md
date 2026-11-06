# AmICitedCampaignPerformanceRowResponse

One stable-ID campaign cost and return aggregate.  `attributed_value_micros` and the three ratios are in the reporting currency, which is what `value_currency` names. The service converts each campaign-day at that day's rate before summing, so a shop buying ads in one currency and measuring value in another gets figures here rather than the NULLs the currency-equality guard used to return.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**channel** | **str** |  | 
**cost_micros** | **int** |  | 
**cost_currency** | **str** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**value_currency** | **str** |  | 
**cac_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**roas** | **float** |  | 
**match_state** | **str** |  | 
**currency_diagnostic** | **str** |  | 
**unpriced_value_currencies** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_campaign_performance_row_response import AmICitedCampaignPerformanceRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCampaignPerformanceRowResponse from a JSON string
am_i_cited_campaign_performance_row_response_instance = AmICitedCampaignPerformanceRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCampaignPerformanceRowResponse.to_json())

# convert the object into a dict
am_i_cited_campaign_performance_row_response_dict = am_i_cited_campaign_performance_row_response_instance.to_dict()
# create an instance of AmICitedCampaignPerformanceRowResponse from a dict
am_i_cited_campaign_performance_row_response_from_dict = AmICitedCampaignPerformanceRowResponse.from_dict(am_i_cited_campaign_performance_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


