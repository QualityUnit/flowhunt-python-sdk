# MmmPriorSensitivity

Review heuristic across explicitly fitted coefficient-prior scales.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**materially_sensitive** | **bool** |  | [optional] [default to False]
**threshold** | **str** |  | [optional] [default to 'material when a channel mean changes sign or moves more than 50 percent relative to the central-prior mean']
**runs** | [**List[MmmPriorSensitivityRun]**](MmmPriorSensitivityRun.md) |  | [optional] [default to []]
**messages** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.mmm_prior_sensitivity import MmmPriorSensitivity

# TODO update the JSON string below
json = "{}"
# create an instance of MmmPriorSensitivity from a JSON string
mmm_prior_sensitivity_instance = MmmPriorSensitivity.from_json(json)
# print the JSON string representation of the object
print(MmmPriorSensitivity.to_json())

# convert the object into a dict
mmm_prior_sensitivity_dict = mmm_prior_sensitivity_instance.to_dict()
# create an instance of MmmPriorSensitivity from a dict
mmm_prior_sensitivity_from_dict = MmmPriorSensitivity.from_dict(mmm_prior_sensitivity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


