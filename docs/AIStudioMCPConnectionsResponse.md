# AIStudioMCPConnectionsResponse

Every client connected to this workspace's AI Studio MCP endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connections** | [**List[AIStudioMCPClientConnection]**](AIStudioMCPClientConnection.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.ai_studio_mcp_connections_response import AIStudioMCPConnectionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioMCPConnectionsResponse from a JSON string
ai_studio_mcp_connections_response_instance = AIStudioMCPConnectionsResponse.from_json(json)
# print the JSON string representation of the object
print(AIStudioMCPConnectionsResponse.to_json())

# convert the object into a dict
ai_studio_mcp_connections_response_dict = ai_studio_mcp_connections_response_instance.to_dict()
# create an instance of AIStudioMCPConnectionsResponse from a dict
ai_studio_mcp_connections_response_from_dict = AIStudioMCPConnectionsResponse.from_dict(ai_studio_mcp_connections_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


