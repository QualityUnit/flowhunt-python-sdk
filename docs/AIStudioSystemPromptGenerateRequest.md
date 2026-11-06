# AIStudioSystemPromptGenerateRequest

Body for POST /v2/aistudio/onboarding/generate-system-prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | What the user said their chatbot should do. | 
**website_url** | **str** | Homepage the chatbot speaks for. Optional — the wizard&#39;s website step can be skipped, and an unreachable site is not an error. | [optional] 

## Example

```python
from flowhunt.models.ai_studio_system_prompt_generate_request import AIStudioSystemPromptGenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AIStudioSystemPromptGenerateRequest from a JSON string
ai_studio_system_prompt_generate_request_instance = AIStudioSystemPromptGenerateRequest.from_json(json)
# print the JSON string representation of the object
print(AIStudioSystemPromptGenerateRequest.to_json())

# convert the object into a dict
ai_studio_system_prompt_generate_request_dict = ai_studio_system_prompt_generate_request_instance.to_dict()
# create an instance of AIStudioSystemPromptGenerateRequest from a dict
ai_studio_system_prompt_generate_request_from_dict = AIStudioSystemPromptGenerateRequest.from_dict(ai_studio_system_prompt_generate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


