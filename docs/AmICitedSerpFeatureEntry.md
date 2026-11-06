# AmICitedSerpFeatureEntry

One thing inside a results-page element: a link, question or search.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**text** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_serp_feature_entry import AmICitedSerpFeatureEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSerpFeatureEntry from a JSON string
am_i_cited_serp_feature_entry_instance = AmICitedSerpFeatureEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedSerpFeatureEntry.to_json())

# convert the object into a dict
am_i_cited_serp_feature_entry_dict = am_i_cited_serp_feature_entry_instance.to_dict()
# create an instance of AmICitedSerpFeatureEntry from a dict
am_i_cited_serp_feature_entry_from_dict = AmICitedSerpFeatureEntry.from_dict(am_i_cited_serp_feature_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


