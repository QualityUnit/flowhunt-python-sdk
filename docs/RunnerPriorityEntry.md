# RunnerPriorityEntry

One (runner_id, harness) pair in a project's ordered runner_priority.  Same runner may appear multiple times in the list with different harnesses (e.g. a laptop with both Claude Code and Codex installed contributes two entries — one per harness — and the project chooses which order to try them in).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runner_id** | **str** |  | 
**harness** | **str** | RunnerKind value (claude_code, cursor, codex, other). | 

## Example

```python
from flowhunt.models.runner_priority_entry import RunnerPriorityEntry

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerPriorityEntry from a JSON string
runner_priority_entry_instance = RunnerPriorityEntry.from_json(json)
# print the JSON string representation of the object
print(RunnerPriorityEntry.to_json())

# convert the object into a dict
runner_priority_entry_dict = runner_priority_entry_instance.to_dict()
# create an instance of RunnerPriorityEntry from a dict
runner_priority_entry_from_dict = RunnerPriorityEntry.from_dict(runner_priority_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


