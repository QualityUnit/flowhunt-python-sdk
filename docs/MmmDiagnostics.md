# MmmDiagnostics

Convergence gate and review requirements for a posterior fit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**passed** | **bool** |  | 
**max_r_hat** | **float** |  | 
**min_effective_sample_size** | **float** |  | 
**divergences** | **int** |  | 
**requires_review** | **bool** |  | [optional] [default to True]
**messages** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.mmm_diagnostics import MmmDiagnostics

# TODO update the JSON string below
json = "{}"
# create an instance of MmmDiagnostics from a JSON string
mmm_diagnostics_instance = MmmDiagnostics.from_json(json)
# print the JSON string representation of the object
print(MmmDiagnostics.to_json())

# convert the object into a dict
mmm_diagnostics_dict = mmm_diagnostics_instance.to_dict()
# create an instance of MmmDiagnostics from a dict
mmm_diagnostics_from_dict = MmmDiagnostics.from_dict(mmm_diagnostics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


