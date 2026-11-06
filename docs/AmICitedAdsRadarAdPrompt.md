# AmICitedAdsRadarAdPrompt

A tracked prompt whose answers carried the ad.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**prompt** | **str** |  | 
**appearances** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ads_radar_ad_prompt import AmICitedAdsRadarAdPrompt

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsRadarAdPrompt from a JSON string
am_i_cited_ads_radar_ad_prompt_instance = AmICitedAdsRadarAdPrompt.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsRadarAdPrompt.to_json())

# convert the object into a dict
am_i_cited_ads_radar_ad_prompt_dict = am_i_cited_ads_radar_ad_prompt_instance.to_dict()
# create an instance of AmICitedAdsRadarAdPrompt from a dict
am_i_cited_ads_radar_ad_prompt_from_dict = AmICitedAdsRadarAdPrompt.from_dict(am_i_cited_ads_radar_ad_prompt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


