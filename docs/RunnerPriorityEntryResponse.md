# RunnerPriorityEntryResponse

Read-side mirror of `RunnerPriorityEntry` on the request side — surfaces the (runner_id, harness) tuple shape persisted in the `agent_team_projects.runner_priority` JSONB column.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runner_id** | **str** | Workspace runner UUID | 
**harness** | **str** | Coding-agent harness (claude_code, cursor, codex, other) | 

## Example

```python
from flowhunt.models.runner_priority_entry_response import RunnerPriorityEntryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerPriorityEntryResponse from a JSON string
runner_priority_entry_response_instance = RunnerPriorityEntryResponse.from_json(json)
# print the JSON string representation of the object
print(RunnerPriorityEntryResponse.to_json())

# convert the object into a dict
runner_priority_entry_response_dict = runner_priority_entry_response_instance.to_dict()
# create an instance of RunnerPriorityEntryResponse from a dict
runner_priority_entry_response_from_dict = RunnerPriorityEntryResponse.from_dict(runner_priority_entry_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


