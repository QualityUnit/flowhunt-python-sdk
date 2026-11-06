# AmICitedMCPConnectionsResponse

Every client connected to this workspace's MCP endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connections** | [**List[AmICitedMCPClientConnection]**](AmICitedMCPClientConnection.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_mcp_connections_response import AmICitedMCPConnectionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMCPConnectionsResponse from a JSON string
am_i_cited_mcp_connections_response_instance = AmICitedMCPConnectionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMCPConnectionsResponse.to_json())

# convert the object into a dict
am_i_cited_mcp_connections_response_dict = am_i_cited_mcp_connections_response_instance.to_dict()
# create an instance of AmICitedMCPConnectionsResponse from a dict
am_i_cited_mcp_connections_response_from_dict = AmICitedMCPConnectionsResponse.from_dict(am_i_cited_mcp_connections_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


