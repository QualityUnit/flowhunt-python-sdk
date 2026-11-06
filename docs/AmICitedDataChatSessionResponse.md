# AmICitedDataChatSessionResponse

The minimal session summary shown in the Agent Mode sidebar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **str** |  | 
**title** | **str** |  | 
**created_at** | **str** |  | 
**last_message_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_data_chat_session_response import AmICitedDataChatSessionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDataChatSessionResponse from a JSON string
am_i_cited_data_chat_session_response_instance = AmICitedDataChatSessionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDataChatSessionResponse.to_json())

# convert the object into a dict
am_i_cited_data_chat_session_response_dict = am_i_cited_data_chat_session_response_instance.to_dict()
# create an instance of AmICitedDataChatSessionResponse from a dict
am_i_cited_data_chat_session_response_from_dict = AmICitedDataChatSessionResponse.from_dict(am_i_cited_data_chat_session_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


