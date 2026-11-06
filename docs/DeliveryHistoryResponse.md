# DeliveryHistoryResponse

One email the dispatcher decided about — sent, failed, or suppressed.  ``sent_at`` is the processing moment for every status, not a delivery time. Personal digests are filed under the public workspace and flagged ``is_personal`` so the console can label them honestly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_id** | **str** |  | 
**workspace_id** | **str** |  | 
**workspace_name** | **str** |  | [optional] 
**is_personal** | **bool** |  | [optional] [default to False]
**recipient_email** | **str** |  | [optional] 
**recipient_name** | **str** |  | [optional] 
**status** | **str** |  | 
**suppressed_reason** | **str** |  | [optional] 
**event_count** | **int** |  | [optional] [default to 0]
**event_types** | **List[str]** |  | [optional] [default to []]
**title** | **str** |  | [optional] 
**sent_at** | **datetime** |  | 
**event_payloads** | **List[Dict[str, object]]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.delivery_history_response import DeliveryHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeliveryHistoryResponse from a JSON string
delivery_history_response_instance = DeliveryHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(DeliveryHistoryResponse.to_json())

# convert the object into a dict
delivery_history_response_dict = delivery_history_response_instance.to_dict()
# create an instance of DeliveryHistoryResponse from a dict
delivery_history_response_from_dict = DeliveryHistoryResponse.from_dict(delivery_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


