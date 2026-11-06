# AmICitedSerpFeature

One element of the results page beside the organic listings.  ``type`` is DataForSEO's item type (``featured_snippet``, ``people_also_ask``, ``local_pack``, ``video``, ``ai_overview``, ...). For an AI Overview ``entries`` are the pages it cites.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] 
**rank_group** | **int** |  | [optional] 
**rank_absolute** | **int** |  | [optional] 
**title** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**entries** | [**List[AmICitedSerpFeatureEntry]**](AmICitedSerpFeatureEntry.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_serp_feature import AmICitedSerpFeature

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSerpFeature from a JSON string
am_i_cited_serp_feature_instance = AmICitedSerpFeature.from_json(json)
# print the JSON string representation of the object
print(AmICitedSerpFeature.to_json())

# convert the object into a dict
am_i_cited_serp_feature_dict = am_i_cited_serp_feature_instance.to_dict()
# create an instance of AmICitedSerpFeature from a dict
am_i_cited_serp_feature_from_dict = AmICitedSerpFeature.from_dict(am_i_cited_serp_feature_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


