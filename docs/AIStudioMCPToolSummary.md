# AIStudioMCPToolSummary

One tool the endpoint serves, as the dashboard lists it.  ``description`` is the tool's own description — the same text the agent is given, so the page cannot describe a tool differently from how it behaves. ``kind`` is ``read`` / ``write`` / ``destructive`` / ``external``, derived from the annotations the tool declares. ``toolset`` is the one area the tool is filed under (``flows``, ``runs``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | 
**kind** | **str** |  | 
**toolset** | **str** |  | 

## Example

```python
from flowhunt.models.ai_studio_mcp_tool_summary import AIStudioMCPToolSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioMCPToolSummary from a JSON string
ai_studio_mcp_tool_summary_instance = AIStudioMCPToolSummary.from_json(json)
# print the JSON string representation of the object
print(AIStudioMCPToolSummary.to_json())

# convert the object into a dict
ai_studio_mcp_tool_summary_dict = ai_studio_mcp_tool_summary_instance.to_dict()
# create an instance of AIStudioMCPToolSummary from a dict
ai_studio_mcp_tool_summary_from_dict = AIStudioMCPToolSummary.from_dict(ai_studio_mcp_tool_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


