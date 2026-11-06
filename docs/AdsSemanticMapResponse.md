# AdsSemanticMapResponse

REST response carrying the ChatGPT Ads 2D semantic map.  One document for the whole ad account; each point names the campaign and ad group it belongs to so the dashboard, a campaign and an ad group can each show the part that concerns them without reprojecting.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**List[AdsSemanticPoint]**](AdsSemanticPoint.md) |  | 
**clusters** | [**List[SemanticCluster]**](SemanticCluster.md) |  | 
**groups** | [**List[AdsSemanticGroupEntry]**](AdsSemanticGroupEntry.md) |  | 
**meta** | [**DomainSemanticMapMeta**](DomainSemanticMapMeta.md) |  | 
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | 
**last_generated_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.ads_semantic_map_response import AdsSemanticMapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AdsSemanticMapResponse from a JSON string
ads_semantic_map_response_instance = AdsSemanticMapResponse.from_json(json)
# print the JSON string representation of the object
print(AdsSemanticMapResponse.to_json())

# convert the object into a dict
ads_semantic_map_response_dict = ads_semantic_map_response_instance.to_dict()
# create an instance of AdsSemanticMapResponse from a dict
ads_semantic_map_response_from_dict = AdsSemanticMapResponse.from_dict(ads_semantic_map_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


