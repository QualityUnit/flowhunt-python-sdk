# WebMcpToolSchema

One agent-callable WebMCP tool declared by the page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] [default to '']
**params** | **List[str]** |  | [optional] [default to []]
**mutating** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.web_mcp_tool_schema import WebMcpToolSchema

# TODO update the JSON string below
json = "{}"
# create an instance of WebMcpToolSchema from a JSON string
web_mcp_tool_schema_instance = WebMcpToolSchema.from_json(json)
# print the JSON string representation of the object
print(WebMcpToolSchema.to_json())

# convert the object into a dict
web_mcp_tool_schema_dict = web_mcp_tool_schema_instance.to_dict()
# create an instance of WebMcpToolSchema from a dict
web_mcp_tool_schema_from_dict = WebMcpToolSchema.from_dict(web_mcp_tool_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


