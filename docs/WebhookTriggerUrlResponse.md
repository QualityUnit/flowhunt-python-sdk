# WebhookTriggerUrlResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vertex_id** | **str** |  | 
**webhook_id** | **str** |  | 
**url** | **str** |  | 
**needs_rotation** | **bool** |  | 

## Example

```python
from flowhunt.models.webhook_trigger_url_response import WebhookTriggerUrlResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookTriggerUrlResponse from a JSON string
webhook_trigger_url_response_instance = WebhookTriggerUrlResponse.from_json(json)
# print the JSON string representation of the object
print(WebhookTriggerUrlResponse.to_json())

# convert the object into a dict
webhook_trigger_url_response_dict = webhook_trigger_url_response_instance.to_dict()
# create an instance of WebhookTriggerUrlResponse from a dict
webhook_trigger_url_response_from_dict = WebhookTriggerUrlResponse.from_dict(webhook_trigger_url_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


