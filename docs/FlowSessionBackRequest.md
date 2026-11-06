# FlowSessionBackRequest

Optional body of a Back request; AI Studio sends it through its BFF.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interactive_auth_enabled** | **bool** | Allow signed-in MCP OAuth for a run Back starts | [optional] [default to False]
**interactive_auth_return_route** | **str** | Same-origin AI Studio route to restore after OAuth | [optional] 
**operation_id** | **str** | Client id of this request. A Back it causes is applied once: a retry with the same id succeeds without going back again | [optional] 

## Example

```python
from flowhunt.models.flow_session_back_request import FlowSessionBackRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowSessionBackRequest from a JSON string
flow_session_back_request_instance = FlowSessionBackRequest.from_json(json)
# print the JSON string representation of the object
print(FlowSessionBackRequest.to_json())

# convert the object into a dict
flow_session_back_request_dict = flow_session_back_request_instance.to_dict()
# create an instance of FlowSessionBackRequest from a dict
flow_session_back_request_from_dict = FlowSessionBackRequest.from_dict(flow_session_back_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


