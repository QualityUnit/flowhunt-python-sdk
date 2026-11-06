# QueueRecipientResponse

One pending recipient behind a queue row, with their own schedule.  Everything but the count is nullable: the queue can outlive the account, and a vanished recipient has no address and no cadence to report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** |  | 
**email** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**pending_count** | **int** |  | [optional] [default to 0]
**frequency** | **str** |  | [optional] 
**next_send_at** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.queue_recipient_response import QueueRecipientResponse

# TODO update the JSON string below
json = "{}"
# create an instance of QueueRecipientResponse from a JSON string
queue_recipient_response_instance = QueueRecipientResponse.from_json(json)
# print the JSON string representation of the object
print(QueueRecipientResponse.to_json())

# convert the object into a dict
queue_recipient_response_dict = queue_recipient_response_instance.to_dict()
# create an instance of QueueRecipientResponse from a dict
queue_recipient_response_from_dict = QueueRecipientResponse.from_dict(queue_recipient_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


