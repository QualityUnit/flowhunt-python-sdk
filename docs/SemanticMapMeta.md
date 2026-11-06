# SemanticMapMeta

Summary metadata for a generated semantic map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**generated_at** | **str** |  | 
**n_points** | **int** |  | 
**n_clusters** | **int** |  | [optional] [default to 0]
**n_skipped** | **int** |  | 
**credits_charged** | **int** |  | 

## Example

```python
from flowhunt.models.semantic_map_meta import SemanticMapMeta

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticMapMeta from a JSON string
semantic_map_meta_instance = SemanticMapMeta.from_json(json)
# print the JSON string representation of the object
print(SemanticMapMeta.to_json())

# convert the object into a dict
semantic_map_meta_dict = semantic_map_meta_instance.to_dict()
# create an instance of SemanticMapMeta from a dict
semantic_map_meta_from_dict = SemanticMapMeta.from_dict(semantic_map_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


