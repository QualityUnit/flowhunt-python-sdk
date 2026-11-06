# SemanticMapStatusResponse

Lightweight generation status, without the points payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | 
**last_generated_at** | **str** |  | [optional] 
**n_points** | **int** |  | [optional] [default to 0]
**n_clusters** | **int** |  | [optional] [default to 0]
**n_skipped** | **int** |  | [optional] [default to 0]
**prompt_updated_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.semantic_map_status_response import SemanticMapStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticMapStatusResponse from a JSON string
semantic_map_status_response_instance = SemanticMapStatusResponse.from_json(json)
# print the JSON string representation of the object
print(SemanticMapStatusResponse.to_json())

# convert the object into a dict
semantic_map_status_response_dict = semantic_map_status_response_instance.to_dict()
# create an instance of SemanticMapStatusResponse from a dict
semantic_map_status_response_from_dict = SemanticMapStatusResponse.from_dict(semantic_map_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


