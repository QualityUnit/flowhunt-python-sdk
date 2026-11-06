# MmmModelVersionResponse

Represent MmmModelVersionResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**model_id** | **str** |  | 
**version** | **int** |  | 
**status** | **str** |  | 
**dataset_fingerprint** | **str** |  | 
**trained_at** | **datetime** |  | 
**result** | [**MmmModelResult**](MmmModelResult.md) |  | 
**diagnostics** | [**MmmDiagnostics**](MmmDiagnostics.md) |  | 
**comparable_to_previous** | **bool** |  | 
**comparability_notes** | **List[str]** |  | 

## Example

```python
from flowhunt.models.mmm_model_version_response import MmmModelVersionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelVersionResponse from a JSON string
mmm_model_version_response_instance = MmmModelVersionResponse.from_json(json)
# print the JSON string representation of the object
print(MmmModelVersionResponse.to_json())

# convert the object into a dict
mmm_model_version_response_dict = mmm_model_version_response_instance.to_dict()
# create an instance of MmmModelVersionResponse from a dict
mmm_model_version_response_from_dict = MmmModelVersionResponse.from_dict(mmm_model_version_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


