# NotificationDeliveryItemSchema

One delivery outcome visible to its authenticated recipient.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_id** | **str** |  | 
**status** | **str** |  | 
**suppressed_reason** | **str** |  | [optional] 
**recipient_email** | **str** |  | [optional] 
**event_count** | **int** |  | 
**event_types** | **List[str]** |  | 
**title** | **str** |  | [optional] 
**items** | **List[str]** |  | 
**sent_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.notification_delivery_item_schema import NotificationDeliveryItemSchema

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationDeliveryItemSchema from a JSON string
notification_delivery_item_schema_instance = NotificationDeliveryItemSchema.from_json(json)
# print the JSON string representation of the object
print(NotificationDeliveryItemSchema.to_json())

# convert the object into a dict
notification_delivery_item_schema_dict = notification_delivery_item_schema_instance.to_dict()
# create an instance of NotificationDeliveryItemSchema from a dict
notification_delivery_item_schema_from_dict = NotificationDeliveryItemSchema.from_dict(notification_delivery_item_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


