# AmICitedAdsRadarAdvertiser

An advertiser, by the name the placement carried (or its domain).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**advertiser** | **str** |  | 
**advertiser_url** | **str** |  | [optional] 
**advertiser_favicon_url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**appearances** | **int** |  | 
**ads** | **int** |  | 
**prompts** | **int** |  | 
**avg_position** | **float** |  | [optional] 
**first_seen** | **datetime** |  | [optional] 
**last_seen** | **datetime** |  | [optional] 
**own** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_ads_radar_advertiser import AmICitedAdsRadarAdvertiser

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsRadarAdvertiser from a JSON string
am_i_cited_ads_radar_advertiser_instance = AmICitedAdsRadarAdvertiser.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsRadarAdvertiser.to_json())

# convert the object into a dict
am_i_cited_ads_radar_advertiser_dict = am_i_cited_ads_radar_advertiser_instance.to_dict()
# create an instance of AmICitedAdsRadarAdvertiser from a dict
am_i_cited_ads_radar_advertiser_from_dict = AmICitedAdsRadarAdvertiser.from_dict(am_i_cited_ads_radar_advertiser_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


