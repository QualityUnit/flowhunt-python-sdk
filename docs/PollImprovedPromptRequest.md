# PollImprovedPromptRequest

Poll a rewrite started by ``improve_prompt``.  ``agent_id`` re-resolves the agent server-side (so ``current_prompt`` and the faithful-rewrite guard never trust a client-sent value); ``job_id`` is the run id returned by the start call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **str** | The agent whose rewrite is being polled | 
**job_id** | **str** | Run id returned by &#x60;improve_prompt&#x60; (its &#x60;job_id&#x60;) | 

## Example

```python
from flowhunt.models.poll_improved_prompt_request import PollImprovedPromptRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PollImprovedPromptRequest from a JSON string
poll_improved_prompt_request_instance = PollImprovedPromptRequest.from_json(json)
# print the JSON string representation of the object
print(PollImprovedPromptRequest.to_json())

# convert the object into a dict
poll_improved_prompt_request_dict = poll_improved_prompt_request_instance.to_dict()
# create an instance of PollImprovedPromptRequest from a dict
poll_improved_prompt_request_from_dict = PollImprovedPromptRequest.from_dict(poll_improved_prompt_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


