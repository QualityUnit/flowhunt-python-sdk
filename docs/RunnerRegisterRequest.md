# RunnerRegisterRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | User-friendly label for this runner (e.g. &#39;laptop&#39;, &#39;CI box&#39;). | 
**working_directory** | **str** | Absolute path on the runner&#39;s host that tasks should execute in. Set once at &#x60;flowhunt runner register --dir &lt;path&gt;&#x60; time. | 
**machine_fingerprint** | **str** | Optional stable identifier for the host (OS + hostname hash). | [optional] 
**detected_agents** | **List[str]** | Agents the daemon detected on the host via &#x60;which&#x60;. The runner&#39;s stored &#x60;kind&#x60; is derived from the first valid &#x60;RunnerKind&#x60; entry here so the CLI never has to declare its kind separately. | [optional] 

## Example

```python
from flowhunt.models.runner_register_request import RunnerRegisterRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerRegisterRequest from a JSON string
runner_register_request_instance = RunnerRegisterRequest.from_json(json)
# print the JSON string representation of the object
print(RunnerRegisterRequest.to_json())

# convert the object into a dict
runner_register_request_dict = runner_register_request_instance.to_dict()
# create an instance of RunnerRegisterRequest from a dict
runner_register_request_from_dict = RunnerRegisterRequest.from_dict(runner_register_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


