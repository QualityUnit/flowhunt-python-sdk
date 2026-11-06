# DomainSemanticMapStatusResponse

Domain map status plus whether any prompt is currently opted in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | 
**last_generated_at** | **str** |  | [optional] 
**n_points** | **int** |  | [optional] [default to 0]
**n_clusters** | **int** |  | [optional] [default to 0]
**n_skipped** | **int** |  | [optional] [default to 0]
**prompt_updated_at** | **str** |  | [optional] 
**has_enabled_prompts** | **bool** |  | 

## Example

```python
from flowhunt.models.domain_semantic_map_status_response import DomainSemanticMapStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DomainSemanticMapStatusResponse from a JSON string
domain_semantic_map_status_response_instance = DomainSemanticMapStatusResponse.from_json(json)
# print the JSON string representation of the object
print(DomainSemanticMapStatusResponse.to_json())

# convert the object into a dict
domain_semantic_map_status_response_dict = domain_semantic_map_status_response_instance.to_dict()
# create an instance of DomainSemanticMapStatusResponse from a dict
domain_semantic_map_status_response_from_dict = DomainSemanticMapStatusResponse.from_dict(domain_semantic_map_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


