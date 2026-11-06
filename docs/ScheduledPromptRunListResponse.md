# ScheduledPromptRunListResponse

One page of historical runs for a scheduled prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ScheduledPromptRun]**](ScheduledPromptRun.md) |  | 
**total** | **int** |  | 
**page** | **int** |  | 
**page_size** | **int** |  | 

## Example

```python
from flowhunt.models.scheduled_prompt_run_list_response import ScheduledPromptRunListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptRunListResponse from a JSON string
scheduled_prompt_run_list_response_instance = ScheduledPromptRunListResponse.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptRunListResponse.to_json())

# convert the object into a dict
scheduled_prompt_run_list_response_dict = scheduled_prompt_run_list_response_instance.to_dict()
# create an instance of ScheduledPromptRunListResponse from a dict
scheduled_prompt_run_list_response_from_dict = ScheduledPromptRunListResponse.from_dict(scheduled_prompt_run_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


