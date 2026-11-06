# FlowResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Agent ID | 
**name** | **str** | Agent name | 
**description** | **str** | Agent description | 
**flow_type** | [**FlowType**](FlowType.md) | Agent type. &#x60;p&#x60; is a public agent from the FlowHunt library; &#x60;v&#x60; is a private agent that belongs to a workspace. | 
**component_count** | **int** | Number of components (nodes) on the published version. Edits made in the draft are not counted until the agent is published. | 
**executed_at** | **str** | Executed at | [optional] 
**category_id** | **str** | The category ID | [optional] 
**enable_cache** | **bool** | Enable cache | 
**last_modified** | **str** | Last modified | [optional] 
**engine_version** | **str** | Flow engine version | [optional] 

## Example

```python
from flowhunt.models.flow_response import FlowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FlowResponse from a JSON string
flow_response_instance = FlowResponse.from_json(json)
# print the JSON string representation of the object
print(FlowResponse.to_json())

# convert the object into a dict
flow_response_dict = flow_response_instance.to_dict()
# create an instance of FlowResponse from a dict
flow_response_from_dict = FlowResponse.from_dict(flow_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


