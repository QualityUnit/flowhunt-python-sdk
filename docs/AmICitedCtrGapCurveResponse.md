# AmICitedCtrGapCurveResponse

Which fit the expectations came from, and whether there was one at all.  `fitted` false is a real answer — a workspace whose curve has never been fitted, or whose weekly refit has not run inside the lookback window. The report renders it as such rather than substituting a published average, which is the comparison it exists to reject.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fitted** | **bool** |  | 
**fitted_date** | **date** |  | [optional] 
**grain** | **str** |  | 
**points** | [**List[AmICitedCtrGapCurvePointResponse]**](AmICitedCtrGapCurvePointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ctr_gap_curve_response import AmICitedCtrGapCurveResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCtrGapCurveResponse from a JSON string
am_i_cited_ctr_gap_curve_response_instance = AmICitedCtrGapCurveResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCtrGapCurveResponse.to_json())

# convert the object into a dict
am_i_cited_ctr_gap_curve_response_dict = am_i_cited_ctr_gap_curve_response_instance.to_dict()
# create an instance of AmICitedCtrGapCurveResponse from a dict
am_i_cited_ctr_gap_curve_response_from_dict = AmICitedCtrGapCurveResponse.from_dict(am_i_cited_ctr_gap_curve_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


