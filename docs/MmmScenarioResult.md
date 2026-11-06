# MmmScenarioResult

Paired-draw outcome comparison for a budget scenario.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** |  | [optional] [default to 'posterior_draw_response_grid_interpolation']
**baseline_spend_micros** | **int** |  | 
**scenario_spend_micros** | **int** |  | 
**baseline_incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | 
**scenario_incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | 
**change** | [**CredibleInterval**](CredibleInterval.md) |  | 
**channel_outcomes** | [**Dict[str, CredibleInterval]**](CredibleInterval.md) |  | 
**platform_outcomes** | [**Dict[str, CredibleInterval]**](CredibleInterval.md) |  | [optional] 

## Example

```python
from flowhunt.models.mmm_scenario_result import MmmScenarioResult

# TODO update the JSON string below
json = "{}"
# create an instance of MmmScenarioResult from a JSON string
mmm_scenario_result_instance = MmmScenarioResult.from_json(json)
# print the JSON string representation of the object
print(MmmScenarioResult.to_json())

# convert the object into a dict
mmm_scenario_result_dict = mmm_scenario_result_instance.to_dict()
# create an instance of MmmScenarioResult from a dict
mmm_scenario_result_from_dict = MmmScenarioResult.from_dict(mmm_scenario_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


