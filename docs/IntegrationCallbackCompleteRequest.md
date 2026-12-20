# IntegrationCallbackCompleteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The one-time code the OAuth callback handed to the dashboard. | 

## Example

```python
from flowhunt.models.integration_callback_complete_request import IntegrationCallbackCompleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IntegrationCallbackCompleteRequest from a JSON string
integration_callback_complete_request_instance = IntegrationCallbackCompleteRequest.from_json(json)
# print the JSON string representation of the object
print(IntegrationCallbackCompleteRequest.to_json())

# convert the object into a dict
integration_callback_complete_request_dict = integration_callback_complete_request_instance.to_dict()
# create an instance of IntegrationCallbackCompleteRequest from a dict
integration_callback_complete_request_from_dict = IntegrationCallbackCompleteRequest.from_dict(integration_callback_complete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


