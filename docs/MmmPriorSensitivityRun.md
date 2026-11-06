# MmmPriorSensitivityRun

One auxiliary prior-scale fit evaluated on paired channel outputs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scale** | **float** |  | 
**passed** | **bool** |  | 
**channel_incremental_outcome** | [**Dict[str, CredibleInterval]**](CredibleInterval.md) |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_prior_sensitivity_run import MmmPriorSensitivityRun

# TODO update the JSON string below
json = "{}"
# create an instance of MmmPriorSensitivityRun from a JSON string
mmm_prior_sensitivity_run_instance = MmmPriorSensitivityRun.from_json(json)
# print the JSON string representation of the object
print(MmmPriorSensitivityRun.to_json())

# convert the object into a dict
mmm_prior_sensitivity_run_dict = mmm_prior_sensitivity_run_instance.to_dict()
# create an instance of MmmPriorSensitivityRun from a dict
mmm_prior_sensitivity_run_from_dict = MmmPriorSensitivityRun.from_dict(mmm_prior_sensitivity_run_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


