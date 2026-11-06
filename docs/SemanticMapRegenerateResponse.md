# SemanticMapRegenerateResponse

Acknowledgement returned after queueing semantic-map regeneration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 

## Example

```python
from flowhunt.models.semantic_map_regenerate_response import SemanticMapRegenerateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticMapRegenerateResponse from a JSON string
semantic_map_regenerate_response_instance = SemanticMapRegenerateResponse.from_json(json)
# print the JSON string representation of the object
print(SemanticMapRegenerateResponse.to_json())

# convert the object into a dict
semantic_map_regenerate_response_dict = semantic_map_regenerate_response_instance.to_dict()
# create an instance of SemanticMapRegenerateResponse from a dict
semantic_map_regenerate_response_from_dict = SemanticMapRegenerateResponse.from_dict(semantic_map_regenerate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


