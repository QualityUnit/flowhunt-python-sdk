# MCPConnectorOAuthStartResponse

Safe UI payload for one per-user authorization request.  Deliberately carries no access/refresh token, authorization code, PKCE verifier, client secret, or raw provider response — the same contract the ``mcp_auth_required`` flow event is held to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_request_id** | **str** |  | 
**connector_id** | **str** |  | 
**connector_name** | **str** |  | 
**provider_label** | **str** |  | [optional] 
**authorization_url** | **str** |  | 
**expires_at** | **str** |  | 

## Example

```python
from flowhunt.models.mcp_connector_o_auth_start_response import MCPConnectorOAuthStartResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MCPConnectorOAuthStartResponse from a JSON string
mcp_connector_o_auth_start_response_instance = MCPConnectorOAuthStartResponse.from_json(json)
# print the JSON string representation of the object
print(MCPConnectorOAuthStartResponse.to_json())

# convert the object into a dict
mcp_connector_o_auth_start_response_dict = mcp_connector_o_auth_start_response_instance.to_dict()
# create an instance of MCPConnectorOAuthStartResponse from a dict
mcp_connector_o_auth_start_response_from_dict = MCPConnectorOAuthStartResponse.from_dict(mcp_connector_o_auth_start_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


