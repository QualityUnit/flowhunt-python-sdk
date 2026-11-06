# RunnerResponse

Single-runner payload — surfaced to the picker, runners page, and the dispatcher branch.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**runner_id** | **str** |  | 
**name** | **str** |  | 
**working_directory** | **str** |  | 
**machine_fingerprint** | **str** |  | [optional] 
**detected_agents** | **List[str]** |  | [optional] 
**status** | **str** |  | 
**last_seen_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 
**created_by** | **str** |  | 

## Example

```python
from flowhunt.models.runner_response import RunnerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerResponse from a JSON string
runner_response_instance = RunnerResponse.from_json(json)
# print the JSON string representation of the object
print(RunnerResponse.to_json())

# convert the object into a dict
runner_response_dict = runner_response_instance.to_dict()
# create an instance of RunnerResponse from a dict
runner_response_from_dict = RunnerResponse.from_dict(runner_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


