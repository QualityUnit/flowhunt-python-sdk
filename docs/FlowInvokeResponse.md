# FlowInvokeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outputs** | **List[object]** | Agent outputs | 
**credit_usage** | [**List[FlowCreditUsage]**](FlowCreditUsage.md) | Agent credit usage | 
**ai_answer** | **str** | AI answer | [optional] 
**credits** | **float** | Credits used | [optional] 
**final** | **bool** | False while the run is still going and credits is only the spend so far; true once it finished (completed or failed) and credits is what it was charged | [optional] [default to True]
**status** | [**FlowInvokeStatus**](FlowInvokeStatus.md) | Status: &#39;success&#39; or &#39;error&#39; | [optional] 
**error_message** | **str** | Error description | [optional] 
**error_type** | **str** | Exception type | [optional] 
**session_id** | **str** | Session ID for polling results via get_flow_results (V3 flows) | [optional] 

## Example

```python
from flowhunt.models.flow_invoke_response import FlowInvokeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FlowInvokeResponse from a JSON string
flow_invoke_response_instance = FlowInvokeResponse.from_json(json)
# print the JSON string representation of the object
print(FlowInvokeResponse.to_json())

# convert the object into a dict
flow_invoke_response_dict = flow_invoke_response_instance.to_dict()
# create an instance of FlowInvokeResponse from a dict
flow_invoke_response_from_dict = FlowInvokeResponse.from_dict(flow_invoke_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


