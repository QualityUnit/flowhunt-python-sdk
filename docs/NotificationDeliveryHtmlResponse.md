# NotificationDeliveryHtmlResponse

Rebuilt HTML for one delivery visible to its recipient.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_id** | **str** |  | 
**subject** | **str** |  | 
**html** | **str** |  | 
**omitted_sections** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.notification_delivery_html_response import NotificationDeliveryHtmlResponse

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationDeliveryHtmlResponse from a JSON string
notification_delivery_html_response_instance = NotificationDeliveryHtmlResponse.from_json(json)
# print the JSON string representation of the object
print(NotificationDeliveryHtmlResponse.to_json())

# convert the object into a dict
notification_delivery_html_response_dict = notification_delivery_html_response_instance.to_dict()
# create an instance of NotificationDeliveryHtmlResponse from a dict
notification_delivery_html_response_from_dict = NotificationDeliveryHtmlResponse.from_dict(notification_delivery_html_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


