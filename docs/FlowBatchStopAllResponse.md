# FlowBatchStopAllResponse

Result of stopping every live row of a batch run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**failed** | **List[str]** | IDs of items that failed to process in bulk operations | [optional] 
**stopped_count** | **int** | Rows stopped: pending rows plus running rows reset to pending. 0 means nothing was live and the run status is unchanged. | 

## Example

```python
from flowhunt.models.flow_batch_stop_all_response import FlowBatchStopAllResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FlowBatchStopAllResponse from a JSON string
flow_batch_stop_all_response_instance = FlowBatchStopAllResponse.from_json(json)
# print the JSON string representation of the object
print(FlowBatchStopAllResponse.to_json())

# convert the object into a dict
flow_batch_stop_all_response_dict = flow_batch_stop_all_response_instance.to_dict()
# create an instance of FlowBatchStopAllResponse from a dict
flow_batch_stop_all_response_from_dict = FlowBatchStopAllResponse.from_dict(flow_batch_stop_all_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


