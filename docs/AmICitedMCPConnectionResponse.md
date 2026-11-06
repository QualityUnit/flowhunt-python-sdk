# AmICitedMCPConnectionResponse

Connection details for the always-on AmICited MCP endpoint.  There is nothing to provision, so this carries no credential: clients obtain one themselves over OAuth, or send an existing workspace API key.  ``tools`` rides along rather than living on its own endpoint: the page needs it on the same render, it is the same read for every workspace, and a second request would only add a second way for the two to disagree. ``request_fee_credits`` rides along for the same reason: the page shows the per-request fee before anyone connects, read from the rate that bills it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mcp_url** | **str** |  | 
**is_plan_eligible** | **bool** |  | 
**tools** | [**List[AmICitedMCPToolSummary]**](AmICitedMCPToolSummary.md) |  | 
**request_fee_credits** | **float** | Credits each billable MCP request costs: tools/call, tools/list, resources/read | 

## Example

```python
from flowhunt.models.am_i_cited_mcp_connection_response import AmICitedMCPConnectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMCPConnectionResponse from a JSON string
am_i_cited_mcp_connection_response_instance = AmICitedMCPConnectionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMCPConnectionResponse.to_json())

# convert the object into a dict
am_i_cited_mcp_connection_response_dict = am_i_cited_mcp_connection_response_instance.to_dict()
# create an instance of AmICitedMCPConnectionResponse from a dict
am_i_cited_mcp_connection_response_from_dict = AmICitedMCPConnectionResponse.from_dict(am_i_cited_mcp_connection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


