# CruxPerformanceImpactResponse

Response for the prompt performance-impact heatmap; available is false when no CrUX data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**rows** | [**List[CruxPromptRow]**](CruxPromptRow.md) |  | [optional] 

## Example

```python
from flowhunt.models.crux_performance_impact_response import CruxPerformanceImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CruxPerformanceImpactResponse from a JSON string
crux_performance_impact_response_instance = CruxPerformanceImpactResponse.from_json(json)
# print the JSON string representation of the object
print(CruxPerformanceImpactResponse.to_json())

# convert the object into a dict
crux_performance_impact_response_dict = crux_performance_impact_response_instance.to_dict()
# create an instance of CruxPerformanceImpactResponse from a dict
crux_performance_impact_response_from_dict = CruxPerformanceImpactResponse.from_dict(crux_performance_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


