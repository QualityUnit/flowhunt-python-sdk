# SemanticMapRegenerateRequest

Request body for semantic-map regeneration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**prompt_id** | **str** |  | 

## Example

```python
from flowhunt.models.semantic_map_regenerate_request import SemanticMapRegenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticMapRegenerateRequest from a JSON string
semantic_map_regenerate_request_instance = SemanticMapRegenerateRequest.from_json(json)
# print the JSON string representation of the object
print(SemanticMapRegenerateRequest.to_json())

# convert the object into a dict
semantic_map_regenerate_request_dict = semantic_map_regenerate_request_instance.to_dict()
# create an instance of SemanticMapRegenerateRequest from a dict
semantic_map_regenerate_request_from_dict = SemanticMapRegenerateRequest.from_dict(semantic_map_regenerate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


