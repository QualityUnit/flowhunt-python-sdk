# DomainSemanticMapResponse

REST response containing the domain-wide 2D semantic map payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**List[DomainSemanticPoint]**](DomainSemanticPoint.md) |  | 
**clusters** | [**List[SemanticCluster]**](SemanticCluster.md) |  | 
**edges** | [**List[SemanticEdge]**](SemanticEdge.md) |  | 
**domains** | [**List[SemanticDomainLegendEntry]**](SemanticDomainLegendEntry.md) |  | 
**meta** | [**DomainSemanticMapMeta**](DomainSemanticMapMeta.md) |  | 
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | 
**last_generated_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.domain_semantic_map_response import DomainSemanticMapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DomainSemanticMapResponse from a JSON string
domain_semantic_map_response_instance = DomainSemanticMapResponse.from_json(json)
# print the JSON string representation of the object
print(DomainSemanticMapResponse.to_json())

# convert the object into a dict
domain_semantic_map_response_dict = domain_semantic_map_response_instance.to_dict()
# create an instance of DomainSemanticMapResponse from a dict
domain_semantic_map_response_from_dict = DomainSemanticMapResponse.from_dict(domain_semantic_map_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


