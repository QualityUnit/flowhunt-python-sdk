# AmICitedAdsRadarResponse

The Ads radar report for one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**totals** | [**AmICitedAdsRadarTotals**](AmICitedAdsRadarTotals.md) |  | 
**previous** | [**AmICitedAdsRadarTotals**](AmICitedAdsRadarTotals.md) |  | 
**per_day** | [**List[AmICitedAdsRadarDay]**](AmICitedAdsRadarDay.md) |  | 
**per_day_by_advertiser** | [**List[AmICitedAdsRadarAdvertiserDay]**](AmICitedAdsRadarAdvertiserDay.md) |  | 
**ads** | [**List[AmICitedAdsRadarAd]**](AmICitedAdsRadarAd.md) |  | 
**advertisers** | [**List[AmICitedAdsRadarAdvertiser]**](AmICitedAdsRadarAdvertiser.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ads_radar_response import AmICitedAdsRadarResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsRadarResponse from a JSON string
am_i_cited_ads_radar_response_instance = AmICitedAdsRadarResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsRadarResponse.to_json())

# convert the object into a dict
am_i_cited_ads_radar_response_dict = am_i_cited_ads_radar_response_instance.to_dict()
# create an instance of AmICitedAdsRadarResponse from a dict
am_i_cited_ads_radar_response_from_dict = AmICitedAdsRadarResponse.from_dict(am_i_cited_ads_radar_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


