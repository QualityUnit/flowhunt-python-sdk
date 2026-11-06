# AmICitedDataChatRequest

One question about this workspace's reports.  The workspace is not a field: it arrives as the authenticated query parameter every AmICited route already carries. A model-supplied workspace is what ``presentation/mcp/amicited/tools/_base.scoped`` exists to prevent, and the rule holds one layer up too.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | The question to answer from this workspace&#39;s reports | 
**session_id** | **str** | Continue this conversation instead of starting one. Omitted, a new session is created and listed in chat history. | [optional] 
**domain_id** | **str** | The domain the reader is looking at. Scopes the answer to it instead of every domain in the workspace. Ownership-verified against the authenticated workspace. | [optional] 
**start_date** | **date** | First day of the window the reader&#39;s header is showing. The agent answers over this unless the question names another window. | [optional] 
**end_date** | **date** | Last day of that window. | [optional] 
**comparison_start_date** | **date** | First day of the baseline the header compares against. Absent means comparison is switched off, which is not the same as comparing against nothing. | [optional] 
**comparison_end_date** | **date** | Last day of that baseline. | [optional] 
**model** | **str** | Built-in model to answer with, from the AI Agent catalog. Omitted, the configured default is used. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_data_chat_request import AmICitedDataChatRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDataChatRequest from a JSON string
am_i_cited_data_chat_request_instance = AmICitedDataChatRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedDataChatRequest.to_json())

# convert the object into a dict
am_i_cited_data_chat_request_dict = am_i_cited_data_chat_request_instance.to_dict()
# create an instance of AmICitedDataChatRequest from a dict
am_i_cited_data_chat_request_from_dict = AmICitedDataChatRequest.from_dict(am_i_cited_data_chat_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


