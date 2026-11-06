# SemanticCluster

One labeled cluster halo on a semantic map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**label** | **str** |  | 
**cx** | **float** |  | 
**cy** | **float** |  | 
**r** | **float** |  | 

## Example

```python
from flowhunt.models.semantic_cluster import SemanticCluster

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticCluster from a JSON string
semantic_cluster_instance = SemanticCluster.from_json(json)
# print the JSON string representation of the object
print(SemanticCluster.to_json())

# convert the object into a dict
semantic_cluster_dict = semantic_cluster_instance.to_dict()
# create an instance of SemanticCluster from a dict
semantic_cluster_from_dict = SemanticCluster.from_dict(semantic_cluster_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


