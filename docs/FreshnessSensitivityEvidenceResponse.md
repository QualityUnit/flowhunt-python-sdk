# FreshnessSensitivityEvidenceResponse

Evidence supporting a prompt freshness-sensitivity measurement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**top_urls** | **int** |  | 
**dated_urls** | **int** |  | 
**fresh_urls** | **int** |  | 
**old_urls** | **int** |  | 
**unknown_urls** | **int** |  | 
**coverage** | **float** |  | [optional] 
**source_at** | **datetime** |  | [optional] 
**computed_at** | **datetime** |  | 
**algorithm_version** | **int** |  | 

## Example

```python
from flowhunt.models.freshness_sensitivity_evidence_response import FreshnessSensitivityEvidenceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessSensitivityEvidenceResponse from a JSON string
freshness_sensitivity_evidence_response_instance = FreshnessSensitivityEvidenceResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessSensitivityEvidenceResponse.to_json())

# convert the object into a dict
freshness_sensitivity_evidence_response_dict = freshness_sensitivity_evidence_response_instance.to_dict()
# create an instance of FreshnessSensitivityEvidenceResponse from a dict
freshness_sensitivity_evidence_response_from_dict = FreshnessSensitivityEvidenceResponse.from_dict(freshness_sensitivity_evidence_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


