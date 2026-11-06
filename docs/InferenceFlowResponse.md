# InferenceFlowResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**flow_id** | **str** | The ID of the flow that created the inference | 
**flow_name** | **str** | The display name of the flow | 
**session_id** | **str** | The flow session id, for deep-linking to the originating conversation | [optional] 

## Example

```python
from flowhunt.models.inference_flow_response import InferenceFlowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InferenceFlowResponse from a JSON string
inference_flow_response_instance = InferenceFlowResponse.from_json(json)
# print the JSON string representation of the object
print(InferenceFlowResponse.to_json())

# convert the object into a dict
inference_flow_response_dict = inference_flow_response_instance.to_dict()
# create an instance of InferenceFlowResponse from a dict
inference_flow_response_from_dict = InferenceFlowResponse.from_dict(inference_flow_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


