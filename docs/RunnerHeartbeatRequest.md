# RunnerHeartbeatRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Current liveness state. Defaults to online. | [optional] [default to 'online']

## Example

```python
from flowhunt.models.runner_heartbeat_request import RunnerHeartbeatRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerHeartbeatRequest from a JSON string
runner_heartbeat_request_instance = RunnerHeartbeatRequest.from_json(json)
# print the JSON string representation of the object
print(RunnerHeartbeatRequest.to_json())

# convert the object into a dict
runner_heartbeat_request_dict = runner_heartbeat_request_instance.to_dict()
# create an instance of RunnerHeartbeatRequest from a dict
runner_heartbeat_request_from_dict = RunnerHeartbeatRequest.from_dict(runner_heartbeat_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


