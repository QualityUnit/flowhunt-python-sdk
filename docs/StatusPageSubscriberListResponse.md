# StatusPageSubscriberListResponse

List of subscribers for a status page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscribers** | [**List[StatusPageSubscriberSchema]**](StatusPageSubscriberSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.status_page_subscriber_list_response import StatusPageSubscriberListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageSubscriberListResponse from a JSON string
status_page_subscriber_list_response_instance = StatusPageSubscriberListResponse.from_json(json)
# print the JSON string representation of the object
print(StatusPageSubscriberListResponse.to_json())

# convert the object into a dict
status_page_subscriber_list_response_dict = status_page_subscriber_list_response_instance.to_dict()
# create an instance of StatusPageSubscriberListResponse from a dict
status_page_subscriber_list_response_from_dict = StatusPageSubscriberListResponse.from_dict(status_page_subscriber_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


