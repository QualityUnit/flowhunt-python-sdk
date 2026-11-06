# AmICitedIdentitySpaceListResponse

Every identity space in the requested workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity_spaces** | [**List[AmICitedIdentitySpaceResponse]**](AmICitedIdentitySpaceResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_identity_space_list_response import AmICitedIdentitySpaceListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIdentitySpaceListResponse from a JSON string
am_i_cited_identity_space_list_response_instance = AmICitedIdentitySpaceListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIdentitySpaceListResponse.to_json())

# convert the object into a dict
am_i_cited_identity_space_list_response_dict = am_i_cited_identity_space_list_response_instance.to_dict()
# create an instance of AmICitedIdentitySpaceListResponse from a dict
am_i_cited_identity_space_list_response_from_dict = AmICitedIdentitySpaceListResponse.from_dict(am_i_cited_identity_space_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


