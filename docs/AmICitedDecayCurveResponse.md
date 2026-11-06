# AmICitedDecayCurveResponse

Which curve snapshot the expectations came from.  One snapshot, applied to both periods. ``fitted`` false means this workspace has no fitted curve at all, so the split is demand against the total rate change and both ``position`` and ``ctr`` are nought at site level — never a published CTR-by-position average, which is the exact comparison the fitted curve exists to replace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fitted** | **bool** |  | 
**fitted_date** | **date** |  | [optional] 
**grain** | [**CtrCurveGrain**](CtrCurveGrain.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_decay_curve_response import AmICitedDecayCurveResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayCurveResponse from a JSON string
am_i_cited_decay_curve_response_instance = AmICitedDecayCurveResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayCurveResponse.to_json())

# convert the object into a dict
am_i_cited_decay_curve_response_dict = am_i_cited_decay_curve_response_instance.to_dict()
# create an instance of AmICitedDecayCurveResponse from a dict
am_i_cited_decay_curve_response_from_dict = AmICitedDecayCurveResponse.from_dict(am_i_cited_decay_curve_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


