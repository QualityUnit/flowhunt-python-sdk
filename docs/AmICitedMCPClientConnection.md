# AmICitedMCPClientConnection

One client currently holding a live OAuth grant on this workspace.  Carries no token material — only what identifies the client to a human and the id needed to revoke it. ``client_name`` is what the client called itself at registration, so it is untrusted display text; the frontend renders it as text and never as markup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection_id** | **str** |  | 
**client_id** | **str** |  | 
**client_name** | **str** |  | 
**dynamically_registered** | **bool** |  | 
**scope** | **str** |  | 
**connected_at** | **str** |  | 
**last_refreshed_at** | **str** |  | 
**expires_at** | **str** |  | 
**all_workspaces** | **bool** | An AmICited Desktop sign-in that covers every workspace of its user | [optional] [default to False]
**user_email** | **str** | Whose sign-in it is; set only on all_workspaces rows | [optional] 
**is_own** | **bool** | True when the grant belongs to the requesting user | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_mcp_client_connection import AmICitedMCPClientConnection

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMCPClientConnection from a JSON string
am_i_cited_mcp_client_connection_instance = AmICitedMCPClientConnection.from_json(json)
# print the JSON string representation of the object
print(AmICitedMCPClientConnection.to_json())

# convert the object into a dict
am_i_cited_mcp_client_connection_dict = am_i_cited_mcp_client_connection_instance.to_dict()
# create an instance of AmICitedMCPClientConnection from a dict
am_i_cited_mcp_client_connection_from_dict = AmICitedMCPClientConnection.from_dict(am_i_cited_mcp_client_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


