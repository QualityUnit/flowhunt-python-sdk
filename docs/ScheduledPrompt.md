# ScheduledPrompt

Public configuration plus the prompt's current and latest runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled_prompt_id** | **str** |  | 
**domain_id** | **str** |  | 
**system_key** | **str** |  | [optional] 
**name** | **str** |  | 
**prompt** | **str** |  | 
**prompt_version** | **int** |  | 
**cron_expr** | **str** |  | 
**timezone** | **str** |  | 
**starts_on** | **date** |  | [optional] 
**window_preset** | [**WindowPreset**](WindowPreset.md) |  | 
**model** | **str** |  | 
**email_mode** | [**EmailMode**](EmailMode.md) |  | 
**status** | [**ScheduledPromptStatus**](ScheduledPromptStatus.md) |  | 
**paused_reason** | [**PausedReason**](PausedReason.md) |  | 
**paused_by_user_id** | **str** |  | 
**paused_at** | **str** |  | 
**next_run_at** | **str** |  | 
**last_run_at** | **str** |  | 
**created_by_user_id** | **str** |  | 
**updated_by_user_id** | **str** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 
**active_run** | [**ScheduledPromptRun**](ScheduledPromptRun.md) |  | [optional] 
**last_run** | [**ScheduledPromptRun**](ScheduledPromptRun.md) |  | [optional] 

## Example

```python
from flowhunt.models.scheduled_prompt import ScheduledPrompt

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPrompt from a JSON string
scheduled_prompt_instance = ScheduledPrompt.from_json(json)
# print the JSON string representation of the object
print(ScheduledPrompt.to_json())

# convert the object into a dict
scheduled_prompt_dict = scheduled_prompt_instance.to_dict()
# create an instance of ScheduledPrompt from a dict
scheduled_prompt_from_dict = ScheduledPrompt.from_dict(scheduled_prompt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


