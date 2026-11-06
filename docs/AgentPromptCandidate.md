# AgentPromptCandidate

One agent a session ran, offered to the caller as a choice.  Carries only what the picker needs to label and identify the choice. The agents' system prompts are deliberately absent so they stay server-side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **str** | Flow node id, or agent id for an agent-team project | 
**agent_name** | **str** | Agent name | 

## Example

```python
from flowhunt.models.agent_prompt_candidate import AgentPromptCandidate

# TODO update the JSON string below
json = "{}"
# create an instance of AgentPromptCandidate from a JSON string
agent_prompt_candidate_instance = AgentPromptCandidate.from_json(json)
# print the JSON string representation of the object
print(AgentPromptCandidate.to_json())

# convert the object into a dict
agent_prompt_candidate_dict = agent_prompt_candidate_instance.to_dict()
# create an instance of AgentPromptCandidate from a dict
agent_prompt_candidate_from_dict = AgentPromptCandidate.from_dict(agent_prompt_candidate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


