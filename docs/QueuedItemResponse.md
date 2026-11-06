# QueuedItemResponse

One kind of message still waiting in a workspace's queue, grouped.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_type** | **str** |  | 
**title** | **str** |  | [optional] 
**count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.queued_item_response import QueuedItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of QueuedItemResponse from a JSON string
queued_item_response_instance = QueuedItemResponse.from_json(json)
# print the JSON string representation of the object
print(QueuedItemResponse.to_json())

# convert the object into a dict
queued_item_response_dict = queued_item_response_instance.to_dict()
# create an instance of QueuedItemResponse from a dict
queued_item_response_from_dict = QueuedItemResponse.from_dict(queued_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


