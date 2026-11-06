# ScheduledPromptCreateRequest

Create one recurring Agent Mode prompt for an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**name** | **str** |  | 
**prompt** | **str** |  | 
**cron_expr** | **str** |  | 
**timezone** | **str** |  | 
**starts_on** | **date** |  | [optional] 
**window_preset** | [**WindowPreset**](WindowPreset.md) |  | [optional] 
**model** | **str** |  | [optional] 
**email_mode** | [**EmailMode**](EmailMode.md) |  | 
**status** | **str** |  | [optional] [default to 'active']

## Example

```python
from flowhunt.models.scheduled_prompt_create_request import ScheduledPromptCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptCreateRequest from a JSON string
scheduled_prompt_create_request_instance = ScheduledPromptCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptCreateRequest.to_json())

# convert the object into a dict
scheduled_prompt_create_request_dict = scheduled_prompt_create_request_instance.to_dict()
# create an instance of ScheduledPromptCreateRequest from a dict
scheduled_prompt_create_request_from_dict = ScheduledPromptCreateRequest.from_dict(scheduled_prompt_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


