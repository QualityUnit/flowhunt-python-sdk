# MmmScenarioResponse

Represent MmmScenarioResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**job_id** | **str** |  | 
**model_version_id** | **str** |  | 
**multipliers** | **Dict[str, float]** |  | 
**result** | [**MmmScenarioResult**](MmmScenarioResult.md) |  | 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.mmm_scenario_response import MmmScenarioResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmScenarioResponse from a JSON string
mmm_scenario_response_instance = MmmScenarioResponse.from_json(json)
# print the JSON string representation of the object
print(MmmScenarioResponse.to_json())

# convert the object into a dict
mmm_scenario_response_dict = mmm_scenario_response_instance.to_dict()
# create an instance of MmmScenarioResponse from a dict
mmm_scenario_response_from_dict = MmmScenarioResponse.from_dict(mmm_scenario_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


