# ScheduledPromptCalendarOccurrence

One future occurrence rendered on the scheduled-prompts calendar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled_prompt_id** | **str** |  | 
**name** | **str** |  | 
**at** | **datetime** |  | 

## Example

```python
from flowhunt.models.scheduled_prompt_calendar_occurrence import ScheduledPromptCalendarOccurrence

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptCalendarOccurrence from a JSON string
scheduled_prompt_calendar_occurrence_instance = ScheduledPromptCalendarOccurrence.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptCalendarOccurrence.to_json())

# convert the object into a dict
scheduled_prompt_calendar_occurrence_dict = scheduled_prompt_calendar_occurrence_instance.to_dict()
# create an instance of ScheduledPromptCalendarOccurrence from a dict
scheduled_prompt_calendar_occurrence_from_dict = ScheduledPromptCalendarOccurrence.from_dict(scheduled_prompt_calendar_occurrence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


