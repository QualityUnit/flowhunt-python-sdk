# ScheduledPromptCalendarResponse

Upcoming occurrences and persisted runs in a calendar range.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**occurrences** | [**List[ScheduledPromptCalendarOccurrence]**](ScheduledPromptCalendarOccurrence.md) |  | 
**runs** | [**List[ScheduledPromptRun]**](ScheduledPromptRun.md) |  | 

## Example

```python
from flowhunt.models.scheduled_prompt_calendar_response import ScheduledPromptCalendarResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptCalendarResponse from a JSON string
scheduled_prompt_calendar_response_instance = ScheduledPromptCalendarResponse.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptCalendarResponse.to_json())

# convert the object into a dict
scheduled_prompt_calendar_response_dict = scheduled_prompt_calendar_response_instance.to_dict()
# create an instance of ScheduledPromptCalendarResponse from a dict
scheduled_prompt_calendar_response_from_dict = ScheduledPromptCalendarResponse.from_dict(scheduled_prompt_calendar_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


