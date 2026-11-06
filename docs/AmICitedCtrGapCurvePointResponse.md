# AmICitedCtrGapCurvePointResponse

One rank on the chart: what the curve expects there, what was earned.  The two series are the report's finding drawn — the fit as the yardstick, the window's measured rate against it — so where they diverge is the point of the whole page rather than a number in a column.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** |  | 
**expected_ctr** | **float** |  | [optional] 
**observed_ctr** | **float** |  | [optional] 
**impressions** | **int** |  | 
**clicks** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_ctr_gap_curve_point_response import AmICitedCtrGapCurvePointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCtrGapCurvePointResponse from a JSON string
am_i_cited_ctr_gap_curve_point_response_instance = AmICitedCtrGapCurvePointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCtrGapCurvePointResponse.to_json())

# convert the object into a dict
am_i_cited_ctr_gap_curve_point_response_dict = am_i_cited_ctr_gap_curve_point_response_instance.to_dict()
# create an instance of AmICitedCtrGapCurvePointResponse from a dict
am_i_cited_ctr_gap_curve_point_response_from_dict = AmICitedCtrGapCurvePointResponse.from_dict(am_i_cited_ctr_gap_curve_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


