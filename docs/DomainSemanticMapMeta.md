# DomainSemanticMapMeta

Summary metadata for a generated domain-wide semantic map.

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
from flowhunt.models.domain_semantic_map_meta import DomainSemanticMapMeta

# TODO update the JSON string below
json = "{}"
# create an instance of DomainSemanticMapMeta from a JSON string
domain_semantic_map_meta_instance = DomainSemanticMapMeta.from_json(json)
# print the JSON string representation of the object
print(DomainSemanticMapMeta.to_json())

# convert the object into a dict
domain_semantic_map_meta_dict = domain_semantic_map_meta_instance.to_dict()
# create an instance of DomainSemanticMapMeta from a dict
domain_semantic_map_meta_from_dict = DomainSemanticMapMeta.from_dict(domain_semantic_map_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


