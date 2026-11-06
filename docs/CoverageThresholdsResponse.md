# CoverageThresholdsResponse

The similarity bands the states were computed with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**covered** | **float** |  | 
**partially_covered** | **float** |  | 

## Example

```python
from flowhunt.models.coverage_thresholds_response import CoverageThresholdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CoverageThresholdsResponse from a JSON string
coverage_thresholds_response_instance = CoverageThresholdsResponse.from_json(json)
# print the JSON string representation of the object
print(CoverageThresholdsResponse.to_json())

# convert the object into a dict
coverage_thresholds_response_dict = coverage_thresholds_response_instance.to_dict()
# create an instance of CoverageThresholdsResponse from a dict
coverage_thresholds_response_from_dict = CoverageThresholdsResponse.from_dict(coverage_thresholds_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


