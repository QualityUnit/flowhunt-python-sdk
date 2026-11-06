# ImprovePromptFromHistoryRequest

Ask for a prompt rewrite derived from one chat session.  The caller supplies only the annotation: the transcript and the agent's current system prompt are resolved server-side from the session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation** | **str** | What the agent should have done instead | 
**agent_id** | **str** | Which agent&#39;s system prompt to improve. Required only when the session ran more than one agent — omit it and read &#x60;candidates&#x60; from the response to learn the choices. | [optional] 

## Example

```python
from flowhunt.models.improve_prompt_from_history_request import ImprovePromptFromHistoryRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ImprovePromptFromHistoryRequest from a JSON string
improve_prompt_from_history_request_instance = ImprovePromptFromHistoryRequest.from_json(json)
# print the JSON string representation of the object
print(ImprovePromptFromHistoryRequest.to_json())

# convert the object into a dict
improve_prompt_from_history_request_dict = improve_prompt_from_history_request_instance.to_dict()
# create an instance of ImprovePromptFromHistoryRequest from a dict
improve_prompt_from_history_request_from_dict = ImprovePromptFromHistoryRequest.from_dict(improve_prompt_from_history_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


