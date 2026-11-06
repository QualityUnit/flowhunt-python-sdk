# MmmScenarioStartRequest

Represent MmmScenarioStartRequest values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**idempotency_key** | **str** |  | 
**model_version_id** | **str** |  | 
**multipliers** | **Dict[str, float]** |  | 

## Example

```python
from flowhunt.models.mmm_scenario_start_request import MmmScenarioStartRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MmmScenarioStartRequest from a JSON string
mmm_scenario_start_request_instance = MmmScenarioStartRequest.from_json(json)
# print the JSON string representation of the object
print(MmmScenarioStartRequest.to_json())

# convert the object into a dict
mmm_scenario_start_request_dict = mmm_scenario_start_request_instance.to_dict()
# create an instance of MmmScenarioStartRequest from a dict
mmm_scenario_start_request_from_dict = MmmScenarioStartRequest.from_dict(mmm_scenario_start_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


