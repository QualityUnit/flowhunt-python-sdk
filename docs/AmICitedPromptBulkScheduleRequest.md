# AmICitedPromptBulkScheduleRequest

Request body to set the scan schedule on multiple AmICited prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**prompt_ids** | **List[str]** | Prompt IDs to reschedule | 
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) | Scan cadence to apply to every prompt | 
**semantic_map_enabled** | **bool** | Optional semantic-map opt-in to apply with the cadence | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_schedule_request import AmICitedPromptBulkScheduleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkScheduleRequest from a JSON string
am_i_cited_prompt_bulk_schedule_request_instance = AmICitedPromptBulkScheduleRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkScheduleRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_schedule_request_dict = am_i_cited_prompt_bulk_schedule_request_instance.to_dict()
# create an instance of AmICitedPromptBulkScheduleRequest from a dict
am_i_cited_prompt_bulk_schedule_request_from_dict = AmICitedPromptBulkScheduleRequest.from_dict(am_i_cited_prompt_bulk_schedule_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


