# WorkspaceQueueSummaryResponse

One workspace's standing in the queue, for the console list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**workspace_name** | **str** |  | 
**owner_email** | **str** |  | [optional] 
**owner_name** | **str** |  | [optional] 
**pending_count** | **int** |  | [optional] [default to 0]
**unsubscribed** | **bool** |  | [optional] [default to False]
**earliest_next_send_at** | **datetime** |  | [optional] 
**queued_items** | [**List[QueuedItemResponse]**](QueuedItemResponse.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.workspace_queue_summary_response import WorkspaceQueueSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceQueueSummaryResponse from a JSON string
workspace_queue_summary_response_instance = WorkspaceQueueSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceQueueSummaryResponse.to_json())

# convert the object into a dict
workspace_queue_summary_response_dict = workspace_queue_summary_response_instance.to_dict()
# create an instance of WorkspaceQueueSummaryResponse from a dict
workspace_queue_summary_response_from_dict = WorkspaceQueueSummaryResponse.from_dict(workspace_queue_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


