# FlowBatchExecuteRequest

Body for the batch execute endpoint.  Selection precedence (highest first): - ``rerun_statuses`` (when non-empty) — re-run only rows in those statuses. - ``rerun_all`` — re-run all non-running rows (pending/completed/failed). - neither set — run only pending rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rerun_all** | **bool** | Re-run all non-running rows (pending/completed/failed). | [optional] [default to False]
**rerun_statuses** | [**List[FlowBatchRowStatus]**](FlowBatchRowStatus.md) | Re-run only rows in these statuses (e.g. [&#39;failed&#39;]). RUNNING is always excluded. Takes precedence over rerun_all. | [optional] 

## Example

```python
from flowhunt.models.flow_batch_execute_request import FlowBatchExecuteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowBatchExecuteRequest from a JSON string
flow_batch_execute_request_instance = FlowBatchExecuteRequest.from_json(json)
# print the JSON string representation of the object
print(FlowBatchExecuteRequest.to_json())

# convert the object into a dict
flow_batch_execute_request_dict = flow_batch_execute_request_instance.to_dict()
# create an instance of FlowBatchExecuteRequest from a dict
flow_batch_execute_request_from_dict = FlowBatchExecuteRequest.from_dict(flow_batch_execute_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


