# AIStudioMCPClientConnection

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
**shared_with_other_workspaces** | **bool** |  | 
**revoke_ends_connection** | **bool** |  | 

## Example

```python
from flowhunt.models.ai_studio_mcp_client_connection import AIStudioMCPClientConnection

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioMCPClientConnection from a JSON string
ai_studio_mcp_client_connection_instance = AIStudioMCPClientConnection.from_json(json)
# print the JSON string representation of the object
print(AIStudioMCPClientConnection.to_json())

# convert the object into a dict
ai_studio_mcp_client_connection_dict = ai_studio_mcp_client_connection_instance.to_dict()
# create an instance of AIStudioMCPClientConnection from a dict
ai_studio_mcp_client_connection_from_dict = AIStudioMCPClientConnection.from_dict(ai_studio_mcp_client_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


