# ClarityTrendPointResponse

One stored day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**sessions** | **int** |  | 
**ai_sessions** | **int** |  | 
**friction_rate** | **float** |  | 
**scroll_depth** | **float** |  | 
**active_seconds** | **float** |  | 

## Example

```python
from flowhunt.models.clarity_trend_point_response import ClarityTrendPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClarityTrendPointResponse from a JSON string
clarity_trend_point_response_instance = ClarityTrendPointResponse.from_json(json)
# print the JSON string representation of the object
print(ClarityTrendPointResponse.to_json())

# convert the object into a dict
clarity_trend_point_response_dict = clarity_trend_point_response_instance.to_dict()
# create an instance of ClarityTrendPointResponse from a dict
clarity_trend_point_response_from_dict = ClarityTrendPointResponse.from_dict(clarity_trend_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


