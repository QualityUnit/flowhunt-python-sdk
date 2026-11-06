# ScheduledPromptUpdateRequest

Apply explicitly supplied mutable fields to a scheduled prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**prompt** | **str** |  | [optional] 
**cron_expr** | **str** |  | [optional] 
**timezone** | **str** |  | [optional] 
**starts_on** | **date** |  | [optional] 
**window_preset** | [**WindowPreset**](WindowPreset.md) |  | [optional] 
**model** | **str** |  | [optional] 
**email_mode** | [**EmailMode**](EmailMode.md) |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.scheduled_prompt_update_request import ScheduledPromptUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptUpdateRequest from a JSON string
scheduled_prompt_update_request_instance = ScheduledPromptUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptUpdateRequest.to_json())

# convert the object into a dict
scheduled_prompt_update_request_dict = scheduled_prompt_update_request_instance.to_dict()
# create an instance of ScheduledPromptUpdateRequest from a dict
scheduled_prompt_update_request_from_dict = ScheduledPromptUpdateRequest.from_dict(scheduled_prompt_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


