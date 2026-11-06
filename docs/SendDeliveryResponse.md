# SendDeliveryResponse

One recipient's email in a send.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_id** | **str** |  | 
**email** | **str** |  | 
**name** | **str** |  | [optional] 
**status** | **str** |  | 
**skip_reason** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**sent_at** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.send_delivery_response import SendDeliveryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SendDeliveryResponse from a JSON string
send_delivery_response_instance = SendDeliveryResponse.from_json(json)
# print the JSON string representation of the object
print(SendDeliveryResponse.to_json())

# convert the object into a dict
send_delivery_response_dict = send_delivery_response_instance.to_dict()
# create an instance of SendDeliveryResponse from a dict
send_delivery_response_from_dict = SendDeliveryResponse.from_dict(send_delivery_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


