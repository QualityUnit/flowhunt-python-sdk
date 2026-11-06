# AmICitedAdsRadarTotals

Headline counts for the sponsored placements AI answers carried.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ads** | **int** |  | 
**advertisers** | **int** |  | 
**distinct_ads** | **int** |  | 
**prompts** | **int** |  | 
**prompts_answered** | **int** |  | 
**own_ads** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ads_radar_totals import AmICitedAdsRadarTotals

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsRadarTotals from a JSON string
am_i_cited_ads_radar_totals_instance = AmICitedAdsRadarTotals.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsRadarTotals.to_json())

# convert the object into a dict
am_i_cited_ads_radar_totals_dict = am_i_cited_ads_radar_totals_instance.to_dict()
# create an instance of AmICitedAdsRadarTotals from a dict
am_i_cited_ads_radar_totals_from_dict = AmICitedAdsRadarTotals.from_dict(am_i_cited_ads_radar_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


