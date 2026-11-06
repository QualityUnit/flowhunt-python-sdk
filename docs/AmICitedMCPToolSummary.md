# AmICitedMCPToolSummary

One tool the endpoint serves, as the dashboard lists it.  ``description`` is the tool's own description — the same text the agent is given, so the page cannot describe a tool differently from how it behaves. ``kind`` is ``read`` / ``write`` / ``destructive`` / ``external``, derived from the annotations the tool declares.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | 
**kind** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_mcp_tool_summary import AmICitedMCPToolSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMCPToolSummary from a JSON string
am_i_cited_mcp_tool_summary_instance = AmICitedMCPToolSummary.from_json(json)
# print the JSON string representation of the object
print(AmICitedMCPToolSummary.to_json())

# convert the object into a dict
am_i_cited_mcp_tool_summary_dict = am_i_cited_mcp_tool_summary_instance.to_dict()
# create an instance of AmICitedMCPToolSummary from a dict
am_i_cited_mcp_tool_summary_from_dict = AmICitedMCPToolSummary.from_dict(am_i_cited_mcp_tool_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


