# AmICitedPlatformConnectionUpsertRequest

Desired external resource mapping for one domain and platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration_id** | **str** |  | 
**external_account_id** | **str** |  | [optional] 
**external_account_ids** | **List[str]** |  | [optional] 
**external_property** | **str** |  | [optional] 
**brand_terms** | **List[str]** |  | [optional] 
**host_export** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_platform_connection_upsert_request import AmICitedPlatformConnectionUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformConnectionUpsertRequest from a JSON string
am_i_cited_platform_connection_upsert_request_instance = AmICitedPlatformConnectionUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformConnectionUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_platform_connection_upsert_request_dict = am_i_cited_platform_connection_upsert_request_instance.to_dict()
# create an instance of AmICitedPlatformConnectionUpsertRequest from a dict
am_i_cited_platform_connection_upsert_request_from_dict = AmICitedPlatformConnectionUpsertRequest.from_dict(am_i_cited_platform_connection_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


