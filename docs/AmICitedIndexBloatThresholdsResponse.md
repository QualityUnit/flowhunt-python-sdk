# AmICitedIndexBloatThresholdsResponse

The thresholds the report was read at, echoed back for the UI's controls.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min_impressions** | **int** |  | 
**max_clicks** | **int** |  | 
**deep_position** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_thresholds_response import AmICitedIndexBloatThresholdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatThresholdsResponse from a JSON string
am_i_cited_index_bloat_thresholds_response_instance = AmICitedIndexBloatThresholdsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatThresholdsResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_thresholds_response_dict = am_i_cited_index_bloat_thresholds_response_instance.to_dict()
# create an instance of AmICitedIndexBloatThresholdsResponse from a dict
am_i_cited_index_bloat_thresholds_response_from_dict = AmICitedIndexBloatThresholdsResponse.from_dict(am_i_cited_index_bloat_thresholds_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


