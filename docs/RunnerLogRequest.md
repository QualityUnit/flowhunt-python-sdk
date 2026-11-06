# RunnerLogRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | A streaming log line the runner wants to surface in the issue&#39;s comments timeline. Each call appends one comment with &#x60;comment_type&#x3D;runner_log&#x60;. The server treats these as progress heartbeats too — the stall reaper resets when one arrives. | 

## Example

```python
from flowhunt.models.runner_log_request import RunnerLogRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerLogRequest from a JSON string
runner_log_request_instance = RunnerLogRequest.from_json(json)
# print the JSON string representation of the object
print(RunnerLogRequest.to_json())

# convert the object into a dict
runner_log_request_dict = runner_log_request_instance.to_dict()
# create an instance of RunnerLogRequest from a dict
runner_log_request_from_dict = RunnerLogRequest.from_dict(runner_log_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


