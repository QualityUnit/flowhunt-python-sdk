# AmICitedAdsRadarDay

The placements seen on one day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**ads** | **int** |  | 
**advertisers** | **int** |  | 
**prompts** | **int** |  | 
**own_ads** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ads_radar_day import AmICitedAdsRadarDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsRadarDay from a JSON string
am_i_cited_ads_radar_day_instance = AmICitedAdsRadarDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsRadarDay.to_json())

# convert the object into a dict
am_i_cited_ads_radar_day_dict = am_i_cited_ads_radar_day_instance.to_dict()
# create an instance of AmICitedAdsRadarDay from a dict
am_i_cited_ads_radar_day_from_dict = AmICitedAdsRadarDay.from_dict(am_i_cited_ads_radar_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


