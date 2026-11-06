# MCPConnectorOAuthAuthorizationUrlResponse

The provider redirect for one live authorization request.  Handed out only to the user the request was minted for: the URL embeds the single-use ``state`` that authenticates the OAuth callback, and the token it earns is bound to that user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_url** | **str** |  | 

## Example

```python
from flowhunt.models.mcp_connector_o_auth_authorization_url_response import MCPConnectorOAuthAuthorizationUrlResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MCPConnectorOAuthAuthorizationUrlResponse from a JSON string
mcp_connector_o_auth_authorization_url_response_instance = MCPConnectorOAuthAuthorizationUrlResponse.from_json(json)
# print the JSON string representation of the object
print(MCPConnectorOAuthAuthorizationUrlResponse.to_json())

# convert the object into a dict
mcp_connector_o_auth_authorization_url_response_dict = mcp_connector_o_auth_authorization_url_response_instance.to_dict()
# create an instance of MCPConnectorOAuthAuthorizationUrlResponse from a dict
mcp_connector_o_auth_authorization_url_response_from_dict = MCPConnectorOAuthAuthorizationUrlResponse.from_dict(mcp_connector_o_auth_authorization_url_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


