# SemanticMapResponse

REST response containing a prompt's semantic scatter-map payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**List[SemanticPoint]**](SemanticPoint.md) |  | 
**clusters** | [**List[SemanticCluster]**](SemanticCluster.md) |  | 
**edges** | [**List[SemanticEdge]**](SemanticEdge.md) |  | 
**domains** | [**List[SemanticScatterDomainScore]**](SemanticScatterDomainScore.md) |  | [optional] [default to []]
**meta** | [**SemanticMapMeta**](SemanticMapMeta.md) |  | 
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | 
**last_generated_at** | **str** |  | [optional] 
**prompt_updated_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.semantic_map_response import SemanticMapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticMapResponse from a JSON string
semantic_map_response_instance = SemanticMapResponse.from_json(json)
# print the JSON string representation of the object
print(SemanticMapResponse.to_json())

# convert the object into a dict
semantic_map_response_dict = semantic_map_response_instance.to_dict()
# create an instance of SemanticMapResponse from a dict
semantic_map_response_from_dict = SemanticMapResponse.from_dict(semantic_map_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


