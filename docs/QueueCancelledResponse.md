# QueueCancelledResponse

How much queued mail a cancellation removed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cancelled** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.queue_cancelled_response import QueueCancelledResponse

# TODO update the JSON string below
json = "{}"
# create an instance of QueueCancelledResponse from a JSON string
queue_cancelled_response_instance = QueueCancelledResponse.from_json(json)
# print the JSON string representation of the object
print(QueueCancelledResponse.to_json())

# convert the object into a dict
queue_cancelled_response_dict = queue_cancelled_response_instance.to_dict()
# create an instance of QueueCancelledResponse from a dict
queue_cancelled_response_from_dict = QueueCancelledResponse.from_dict(queue_cancelled_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


