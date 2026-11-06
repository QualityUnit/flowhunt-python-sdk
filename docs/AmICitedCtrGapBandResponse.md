# AmICitedCtrGapBandResponse

The band the report was read over, echoed back for the UI's controls.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position_min** | **float** |  | 
**position_max** | **float** |  | 
**min_impressions** | **int** |  | 
**min_gap_ratio** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ctr_gap_band_response import AmICitedCtrGapBandResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCtrGapBandResponse from a JSON string
am_i_cited_ctr_gap_band_response_instance = AmICitedCtrGapBandResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCtrGapBandResponse.to_json())

# convert the object into a dict
am_i_cited_ctr_gap_band_response_dict = am_i_cited_ctr_gap_band_response_instance.to_dict()
# create an instance of AmICitedCtrGapBandResponse from a dict
am_i_cited_ctr_gap_band_response_from_dict = AmICitedCtrGapBandResponse.from_dict(am_i_cited_ctr_gap_band_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


