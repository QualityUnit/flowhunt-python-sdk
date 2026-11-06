# ScheduledPromptListResponse

All scheduled prompts for a domain and the workspace's active cap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ScheduledPrompt]**](ScheduledPrompt.md) |  | 
**total** | **int** |  | 
**active_limit** | **int** |  | 

## Example

```python
from flowhunt.models.scheduled_prompt_list_response import ScheduledPromptListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledPromptListResponse from a JSON string
scheduled_prompt_list_response_instance = ScheduledPromptListResponse.from_json(json)
# print the JSON string representation of the object
print(ScheduledPromptListResponse.to_json())

# convert the object into a dict
scheduled_prompt_list_response_dict = scheduled_prompt_list_response_instance.to_dict()
# create an instance of ScheduledPromptListResponse from a dict
scheduled_prompt_list_response_from_dict = ScheduledPromptListResponse.from_dict(scheduled_prompt_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


