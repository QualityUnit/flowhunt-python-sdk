# MmmScenarioListResponse

Represent MmmScenarioListResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MmmScenarioResponse]**](MmmScenarioResponse.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_scenario_list_response import MmmScenarioListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmScenarioListResponse from a JSON string
mmm_scenario_list_response_instance = MmmScenarioListResponse.from_json(json)
# print the JSON string representation of the object
print(MmmScenarioListResponse.to_json())

# convert the object into a dict
mmm_scenario_list_response_dict = mmm_scenario_list_response_instance.to_dict()
# create an instance of MmmScenarioListResponse from a dict
mmm_scenario_list_response_from_dict = MmmScenarioListResponse.from_dict(mmm_scenario_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


