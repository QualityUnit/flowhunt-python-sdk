# ImprovedPromptFromHistoryResponse

A prompt suggestion derived from one chat session.  ``suggested_prompt`` is populated only when exactly one agent was resolved. When the session ran several agents the suggestion is withheld and ``candidates`` carries the choices for the caller to pick from — guessing which prompt to rewrite is never acceptable. An empty ``candidates`` list means the session has no editable system prompt (e.g. a legacy V2 agent).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**candidates** | [**List[AgentPromptCandidate]**](AgentPromptCandidate.md) | Agents in this session that own an editable prompt | 
**agent_id** | **str** | The agent the suggestion applies to | [optional] 
**current_prompt** | **str** | The agent&#39;s system prompt as it stands today | [optional] 
**suggested_prompt** | **str** | The suggested replacement system prompt | [optional] 
**rationale** | **str** | Short explanation of what the suggestion addresses | [optional] 
**status** | [**SuggestionStatus**](SuggestionStatus.md) | PENDING while the suggester flow runs (poll &#x60;job_id&#x60;), SUCCESS once a usable rewrite is ready, FAILED when the run produced none. Absent when the response only offers agent &#x60;candidates&#x60;. | [optional] 
**job_id** | **str** | Run id to poll via &#x60;improve_prompt/status&#x60; while &#x60;status&#x60; is PENDING | [optional] 
**run_failed** | **bool** | True when &#x60;status&#x60; is FAILED because the run itself failed or timed out, so retrying is the answer and rewording the annotation is not | [optional] [default to False]

## Example

```python
from flowhunt.models.improved_prompt_from_history_response import ImprovedPromptFromHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ImprovedPromptFromHistoryResponse from a JSON string
improved_prompt_from_history_response_instance = ImprovedPromptFromHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(ImprovedPromptFromHistoryResponse.to_json())

# convert the object into a dict
improved_prompt_from_history_response_dict = improved_prompt_from_history_response_instance.to_dict()
# create an instance of ImprovedPromptFromHistoryResponse from a dict
improved_prompt_from_history_response_from_dict = ImprovedPromptFromHistoryResponse.from_dict(improved_prompt_from_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


