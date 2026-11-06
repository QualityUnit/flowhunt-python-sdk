# RunnerResultRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Terminal status the runner is reporting. Must be one of &#x60;done&#x60;, &#x60;failed&#x60;, &#x60;human_input_needed&#x60;. The runner cannot park a task back in &#x60;open&#x60; or &#x60;in_progress&#x60; via this endpoint. | 
**summary** | **str** | Final summary the runner wants to append to the issue&#39;s comments timeline. Optional — useful for surfacing what the coding agent actually did. | [optional] 

## Example

```python
from flowhunt.models.runner_result_request import RunnerResultRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerResultRequest from a JSON string
runner_result_request_instance = RunnerResultRequest.from_json(json)
# print the JSON string representation of the object
print(RunnerResultRequest.to_json())

# convert the object into a dict
runner_result_request_dict = runner_result_request_instance.to_dict()
# create an instance of RunnerResultRequest from a dict
runner_result_request_from_dict = RunnerResultRequest.from_dict(runner_result_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


