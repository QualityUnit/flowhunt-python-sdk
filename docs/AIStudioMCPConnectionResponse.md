# AIStudioMCPConnectionResponse

Connection details for the always-on AI Studio MCP endpoint.  There is nothing to provision, so this carries no credential: clients obtain one themselves over OAuth.  ``tools`` rides along rather than living on its own endpoint: the page needs it on the same render and it is the same read for every workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mcp_url** | **str** |  | 
**is_plan_eligible** | **bool** |  | 
**tools** | [**List[AIStudioMCPToolSummary]**](AIStudioMCPToolSummary.md) |  | 

## Example

```python
from flowhunt.models.ai_studio_mcp_connection_response import AIStudioMCPConnectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioMCPConnectionResponse from a JSON string
ai_studio_mcp_connection_response_instance = AIStudioMCPConnectionResponse.from_json(json)
# print the JSON string representation of the object
print(AIStudioMCPConnectionResponse.to_json())

# convert the object into a dict
ai_studio_mcp_connection_response_dict = ai_studio_mcp_connection_response_instance.to_dict()
# create an instance of AIStudioMCPConnectionResponse from a dict
ai_studio_mcp_connection_response_from_dict = AIStudioMCPConnectionResponse.from_dict(ai_studio_mcp_connection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


