# AmICitedIdentitySpaceResponse

One named space and its complete domain membership.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**space_id** | **str** |  | 
**name** | **str** |  | 
**domain_ids** | **List[str]** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**generation** | [**AmICitedIdentitySpaceGenerationResponse**](AmICitedIdentitySpaceGenerationResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_identity_space_response import AmICitedIdentitySpaceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIdentitySpaceResponse from a JSON string
am_i_cited_identity_space_response_instance = AmICitedIdentitySpaceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIdentitySpaceResponse.to_json())

# convert the object into a dict
am_i_cited_identity_space_response_dict = am_i_cited_identity_space_response_instance.to_dict()
# create an instance of AmICitedIdentitySpaceResponse from a dict
am_i_cited_identity_space_response_from_dict = AmICitedIdentitySpaceResponse.from_dict(am_i_cited_identity_space_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


