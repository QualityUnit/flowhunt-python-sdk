# AmICitedPlatformConnectionResponse

A persisted domain-to-platform resource mapping.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**connection_id** | **str** |  | 
**domain_id** | **str** |  | 
**platform** | [**AmICitedPlatform**](AmICitedPlatform.md) |  | 
**integration_id** | **str** |  | 
**account_name** | **str** |  | [optional] 
**external_account_id** | **str** |  | [optional] 
**external_account_ids** | **List[str]** |  | [optional] 
**external_property** | **str** |  | [optional] 
**brand_terms** | **List[str]** |  | 
**auto_indexing_enabled** | **bool** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_platform_connection_response import AmICitedPlatformConnectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformConnectionResponse from a JSON string
am_i_cited_platform_connection_response_instance = AmICitedPlatformConnectionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformConnectionResponse.to_json())

# convert the object into a dict
am_i_cited_platform_connection_response_dict = am_i_cited_platform_connection_response_instance.to_dict()
# create an instance of AmICitedPlatformConnectionResponse from a dict
am_i_cited_platform_connection_response_from_dict = AmICitedPlatformConnectionResponse.from_dict(am_i_cited_platform_connection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


