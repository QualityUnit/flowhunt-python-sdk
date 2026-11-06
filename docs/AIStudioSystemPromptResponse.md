# AIStudioSystemPromptResponse

A chatbot persona written from the AI Studio wizard's answers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**system_prompt** | **str** | System message for the generated flow&#39;s AI Agent node. | 
**agent_name** | **str** | Short display name for the chatbot. | 
**greeting** | **str** | The chatbot&#39;s opening message to a visitor. | 
**starter_questions** | **List[str]** | Questions a visitor would plausibly open the chat with. | [optional] 

## Example

```python
from flowhunt.models.ai_studio_system_prompt_response import AIStudioSystemPromptResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioSystemPromptResponse from a JSON string
ai_studio_system_prompt_response_instance = AIStudioSystemPromptResponse.from_json(json)
# print the JSON string representation of the object
print(AIStudioSystemPromptResponse.to_json())

# convert the object into a dict
ai_studio_system_prompt_response_dict = ai_studio_system_prompt_response_instance.to_dict()
# create an instance of AIStudioSystemPromptResponse from a dict
ai_studio_system_prompt_response_from_dict = AIStudioSystemPromptResponse.from_dict(ai_studio_system_prompt_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


