# FlowSessionViewResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **str** | Session ID | 
**chatbot_id** | **str** | Chatbot ID | [optional] 
**flow_id** | **str** | Agent ID | 
**workspace_id** | **str** | Workspace ID | 
**created_at** | **str** | Created at | 
**last_msg_at** | **str** | Last message at | [optional] 
**msg_count** | **int** | Message count | [optional] 
**credits** | **int** | Credits | [optional] 
**llm_credits** | **int** | Part of credits consumed by LLM calls; the rest is tool and step charges | [optional] 
**chatbot_name** | **str** | Chatbot name | [optional] 
**flow_name** | **str** | Agent name | [optional] 
**tags** | **List[str]** | Tags | [optional] 
**duration** | **int** | Duration | [optional] 
**ipaddress** | **str** | IP address | [optional] 
**url** | **str** | Start URL | [optional] 
**positive_feedback_count** | **int** | Positive feedback count | [optional] 
**negative_feedback_count** | **int** | Negative feedback count | [optional] 
**error_message_count** | **int** | Error message  count | [optional] 
**chat_session_title** | **str** | Auto-generated chat session title | [optional] 
**initial_input_message** | **str** | First end-user message of the session, captured for display only. Not indexed in Elasticsearch. | [optional] 
**variables** | **Dict[str, str]** | Pre-chat / session variables supplied by the caller at session creation (e.g. visitor name, email, phone). Only present when non-empty values were submitted. | [optional] 
**executed_on** | **str** | Whether this session ran on the FlowHunt cloud or on a self-hosted local runner. Legacy rows persisted before this attribution existed return null and are treated as cloud. | [optional] 
**runner_id** | **str** | ID of the local runner that executed the session — set only when &#x60;&#x60;executed_on &#x3D;&#x3D; \&quot;runner\&quot;&#x60;&#x60;. | [optional] 
**runner_name** | **str** | Human-readable label of the local runner — set only when &#x60;&#x60;executed_on &#x3D;&#x3D; \&quot;runner\&quot;&#x60;&#x60;. | [optional] 
**improvement_annotations** | [**List[SessionImprovementAnnotation]**](SessionImprovementAnnotation.md) | &#39;The agent should have done X instead&#39; notes left on this session when a user asked to improve the responsible agent&#39;s prompt from it. Oldest first; null when nobody has flagged it. | [optional] 
**escalated** | **bool** | Whether the conversation was handed off to a human — true once any human_assist step ran in the session. Sessions that never escalated, including rows persisted before this existed, return false. | [optional] [default to False]

## Example

```python
from flowhunt.models.flow_session_view_response import FlowSessionViewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FlowSessionViewResponse from a JSON string
flow_session_view_response_instance = FlowSessionViewResponse.from_json(json)
# print the JSON string representation of the object
print(FlowSessionViewResponse.to_json())

# convert the object into a dict
flow_session_view_response_dict = flow_session_view_response_instance.to_dict()
# create an instance of FlowSessionViewResponse from a dict
flow_session_view_response_from_dict = FlowSessionViewResponse.from_dict(flow_session_view_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


