# FlowSessionSearchRequest

The phrase the commerceSearch bar sends to ``/flows/sessions/search``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | The phrase typed in the search bar | 

## Example

```python
from flowhunt.models.flow_session_search_request import FlowSessionSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowSessionSearchRequest from a JSON string
flow_session_search_request_instance = FlowSessionSearchRequest.from_json(json)
# print the JSON string representation of the object
print(FlowSessionSearchRequest.to_json())

# convert the object into a dict
flow_session_search_request_dict = flow_session_search_request_instance.to_dict()
# create an instance of FlowSessionSearchRequest from a dict
flow_session_search_request_from_dict = FlowSessionSearchRequest.from_dict(flow_session_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


