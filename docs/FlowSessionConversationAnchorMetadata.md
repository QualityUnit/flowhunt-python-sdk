# FlowSessionConversationAnchorMetadata

Metadata for conversation anchor events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**can_go_back** | **bool** | Whether the visitor can go back to the previous anchor | 
**back_keywords** | **List[str]** | The current anchor&#39;s Back Keywords, empty when it does not allow Back. The chat disables buttons that send one of them while &#x60;&#x60;can_go_back&#x60;&#x60; is false | [optional] 
**went_back** | **bool** | True when a step back emitted the event. The chat ends the turn here unless &#x60;&#x60;asks_again&#x60;&#x60; is set | [optional] [default to False]
**asks_again** | **bool** | True when a run follows the step back to ask the previous anchor&#39;s question again, so the chat keeps waiting for it | [optional] [default to False]
**replay_message_ids** | **List[str]** | On a step back that does not ask again, the &#x60;&#x60;message_id&#x60;&#x60; of each message the bot sent right after the previous anchor, in order. The chat shows those messages again; no copies are sent | [optional] 

## Example

```python
from flowhunt.models.flow_session_conversation_anchor_metadata import FlowSessionConversationAnchorMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of FlowSessionConversationAnchorMetadata from a JSON string
flow_session_conversation_anchor_metadata_instance = FlowSessionConversationAnchorMetadata.from_json(json)
# print the JSON string representation of the object
print(FlowSessionConversationAnchorMetadata.to_json())

# convert the object into a dict
flow_session_conversation_anchor_metadata_dict = flow_session_conversation_anchor_metadata_instance.to_dict()
# create an instance of FlowSessionConversationAnchorMetadata from a dict
flow_session_conversation_anchor_metadata_from_dict = FlowSessionConversationAnchorMetadata.from_dict(flow_session_conversation_anchor_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


