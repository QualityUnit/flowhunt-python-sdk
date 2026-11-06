# ApplyImprovedPromptRequest

Write a reviewed system prompt back to one agent.  ``prompt_text`` is the text the user actually reviewed, which may differ from the suggestion they were shown, so it is never read from a server-side stash.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **str** | The agent whose system prompt is rewritten | 
**prompt_text** | **str** | The reviewed system prompt to write to the draft | 

## Example

```python
from flowhunt.models.apply_improved_prompt_request import ApplyImprovedPromptRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApplyImprovedPromptRequest from a JSON string
apply_improved_prompt_request_instance = ApplyImprovedPromptRequest.from_json(json)
# print the JSON string representation of the object
print(ApplyImprovedPromptRequest.to_json())

# convert the object into a dict
apply_improved_prompt_request_dict = apply_improved_prompt_request_instance.to_dict()
# create an instance of ApplyImprovedPromptRequest from a dict
apply_improved_prompt_request_from_dict = ApplyImprovedPromptRequest.from_dict(apply_improved_prompt_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


