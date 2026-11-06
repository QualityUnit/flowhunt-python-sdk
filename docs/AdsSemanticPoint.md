# AdsSemanticPoint

One plotted point on the ChatGPT Ads semantic map.  Every point carries the ids of the campaign and ad group it belongs to, because the map is projected **once for the whole ad account** and the three surfaces that show it (account dashboard, campaign detail, ad group) filter that one projection. A shared projection is what keeps a hint in the same place whichever surface you look at it from — reprojecting per scope would move it.  ``group`` is the colour key: a hint and the pages its ad group targets share one. Fan-out queries belong to no ad group and carry ``None``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | [**AdsSemanticPointType**](AdsSemanticPointType.md) |  | 
**x** | **float** |  | 
**y** | **float** |  | 
**cluster** | **str** |  | [optional] 
**label** | **str** |  | 
**group** | **str** |  | [optional] 
**group_id** | **str** |  | [optional] 
**campaign_id** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**element** | **str** |  | [optional] 
**prompt_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.ads_semantic_point import AdsSemanticPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AdsSemanticPoint from a JSON string
ads_semantic_point_instance = AdsSemanticPoint.from_json(json)
# print the JSON string representation of the object
print(AdsSemanticPoint.to_json())

# convert the object into a dict
ads_semantic_point_dict = ads_semantic_point_instance.to_dict()
# create an instance of AdsSemanticPoint from a dict
ads_semantic_point_from_dict = AdsSemanticPoint.from_dict(ads_semantic_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


