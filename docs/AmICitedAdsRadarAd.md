# AmICitedAdsRadarAd

One of the most shown ads, described by its newest placement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**snippet** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**advertiser** | **str** |  | 
**advertiser_url** | **str** |  | [optional] 
**advertiser_favicon_url** | **str** |  | [optional] 
**appearances** | **int** |  | 
**avg_position** | **float** |  | [optional] 
**providers** | **Dict[str, int]** |  | 
**prompts** | [**List[AmICitedAdsRadarAdPrompt]**](AmICitedAdsRadarAdPrompt.md) |  | [optional] [default to []]
**first_seen** | **datetime** |  | [optional] 
**last_seen** | **datetime** |  | [optional] 
**own** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_ads_radar_ad import AmICitedAdsRadarAd

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsRadarAd from a JSON string
am_i_cited_ads_radar_ad_instance = AmICitedAdsRadarAd.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsRadarAd.to_json())

# convert the object into a dict
am_i_cited_ads_radar_ad_dict = am_i_cited_ads_radar_ad_instance.to_dict()
# create an instance of AmICitedAdsRadarAd from a dict
am_i_cited_ads_radar_ad_from_dict = AmICitedAdsRadarAd.from_dict(am_i_cited_ads_radar_ad_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


