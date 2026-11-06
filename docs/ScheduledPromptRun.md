# ScheduledPromptRun

Public result fields for one scheduled-prompt occurrence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**scheduled_prompt_id** | **str** |  | 
**scheduled_prompt_name** | **str** |  | 
**domain_id** | **str** |  | 
**trigger** | [**RunTrigger**](RunTrigger.md) |  | 
**scheduled_for** | **datetime** |  | 
**status** | [**RunStatus**](RunStatus.md) |  | 
**outcome** | [**RunOutcome**](RunOutcome.md) |  | 
**prompt_version** | **int** |  | 
**window_start** | **date** |  | 
**window_end** | **date** |  | 
**comparison_start** | **date** |  | 
**comparison_end** | **date** |  | 
**session_id** | **str** |  | 
**inbox_entry_id** | **str** |  | 
**headline** | **str** |  | 
**summary** | **str** |  | 
**error** | **str** |  | 
**triggered_by_user_id** | **str** |  | 
**started_at** | **datetime** |  | 
**finished_at** | **datetime** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.scheduled_prompt_run import ScheduledPromptRun

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptRun from a JSON string
scheduled_prompt_run_instance = ScheduledPromptRun.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptRun.to_json())

# convert the object into a dict
scheduled_prompt_run_dict = scheduled_prompt_run_instance.to_dict()
# create an instance of ScheduledPromptRun from a dict
scheduled_prompt_run_from_dict = ScheduledPromptRun.from_dict(scheduled_prompt_run_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


