# AmICitedIdentitySpaceUpsertRequest

The complete desired name and membership of one identity space.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**domain_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_identity_space_upsert_request import AmICitedIdentitySpaceUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIdentitySpaceUpsertRequest from a JSON string
am_i_cited_identity_space_upsert_request_instance = AmICitedIdentitySpaceUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedIdentitySpaceUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_identity_space_upsert_request_dict = am_i_cited_identity_space_upsert_request_instance.to_dict()
# create an instance of AmICitedIdentitySpaceUpsertRequest from a dict
am_i_cited_identity_space_upsert_request_from_dict = AmICitedIdentitySpaceUpsertRequest.from_dict(am_i_cited_identity_space_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


