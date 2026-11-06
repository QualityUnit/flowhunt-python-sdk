# NotificationDeliveriesResponse

One page of the authenticated recipient's delivery history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[NotificationDeliveryItemSchema]**](NotificationDeliveryItemSchema.md) |  | 
**total** | **int** |  | 
**page** | **int** |  | 
**page_size** | **int** |  | 

## Example

```python
from flowhunt.models.notification_deliveries_response import NotificationDeliveriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationDeliveriesResponse from a JSON string
notification_deliveries_response_instance = NotificationDeliveriesResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationDeliveriesResponse.to_json())

# convert the object into a dict
notification_deliveries_response_dict = notification_deliveries_response_instance.to_dict()
# create an instance of NotificationDeliveriesResponse from a dict
notification_deliveries_response_from_dict = NotificationDeliveriesResponse.from_dict(notification_deliveries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


