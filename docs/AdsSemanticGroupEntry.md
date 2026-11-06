# AdsSemanticGroupEntry

One row of the ad-group legend: its colour and how much of the map it owns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group** | **str** |  | 
**group_id** | **str** |  | 
**campaign_id** | **str** |  | [optional] 
**count** | **int** |  | 
**color** | **str** |  | 
**hints** | **int** |  | 
**pages** | **int** |  | 

## Example

```python
from flowhunt.models.ads_semantic_group_entry import AdsSemanticGroupEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AdsSemanticGroupEntry from a JSON string
ads_semantic_group_entry_instance = AdsSemanticGroupEntry.from_json(json)
# print the JSON string representation of the object
print(AdsSemanticGroupEntry.to_json())

# convert the object into a dict
ads_semantic_group_entry_dict = ads_semantic_group_entry_instance.to_dict()
# create an instance of AdsSemanticGroupEntry from a dict
ads_semantic_group_entry_from_dict = AdsSemanticGroupEntry.from_dict(ads_semantic_group_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


