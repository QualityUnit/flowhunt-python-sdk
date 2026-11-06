# FlowSessionMCPAuthRequiredMetadata

Safe per-user MCP OAuth authorization prompt metadata.  Deliberately excludes access tokens, refresh tokens, PKCE verifiers, and provider client credentials — and, since the event is polled by readers who present nothing but a session id, the authorization URL too. The card fetches that from ``GET /v2/mcp_connectors/oauth/requests/{request_id}/url``, which is authenticated and answers only the user the request was minted for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_request_id** | **str** |  | 
**connector_id** | **str** |  | 
**connector_name** | **str** |  | 
**provider_label** | **str** |  | [optional] 
**authorization_url** | **str** |  | [optional] [default to '']
**expires_at** | **str** |  | 

## Example

```python
from flowhunt.models.flow_session_mcp_auth_required_metadata import FlowSessionMCPAuthRequiredMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of FlowSessionMCPAuthRequiredMetadata from a JSON string
flow_session_mcp_auth_required_metadata_instance = FlowSessionMCPAuthRequiredMetadata.from_json(json)
# print the JSON string representation of the object
print(FlowSessionMCPAuthRequiredMetadata.to_json())

# convert the object into a dict
flow_session_mcp_auth_required_metadata_dict = flow_session_mcp_auth_required_metadata_instance.to_dict()
# create an instance of FlowSessionMCPAuthRequiredMetadata from a dict
flow_session_mcp_auth_required_metadata_from_dict = FlowSessionMCPAuthRequiredMetadata.from_dict(flow_session_mcp_auth_required_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


