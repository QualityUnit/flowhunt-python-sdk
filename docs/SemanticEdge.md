# SemanticEdge

A structural query -> prompt edge (not similarity-based).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **str** |  | 
**to** | **str** |  | 
**prompt_id** | **str** |  | 

## Example

```python
from flowhunt.models.semantic_edge import SemanticEdge

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticEdge from a JSON string
semantic_edge_instance = SemanticEdge.from_json(json)
# print the JSON string representation of the object
print(SemanticEdge.to_json())

# convert the object into a dict
semantic_edge_dict = semantic_edge_instance.to_dict()
# create an instance of SemanticEdge from a dict
semantic_edge_from_dict = SemanticEdge.from_dict(semantic_edge_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


