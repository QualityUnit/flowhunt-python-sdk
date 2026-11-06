# AmICitedEshopLtvCurvePoint

What a customer has accrued this many months after acquisition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**months_since** | **int** |  | 
**customers** | **int** |  | 
**revenue_per_customer_micros** | **float** | Null with no customers at this point — no lifetime value, rather than a lifetime value of nothing. | 
**contribution_per_customer_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_curve_point import AmICitedEshopLtvCurvePoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvCurvePoint from a JSON string
am_i_cited_eshop_ltv_curve_point_instance = AmICitedEshopLtvCurvePoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvCurvePoint.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_curve_point_dict = am_i_cited_eshop_ltv_curve_point_instance.to_dict()
# create an instance of AmICitedEshopLtvCurvePoint from a dict
am_i_cited_eshop_ltv_curve_point_from_dict = AmICitedEshopLtvCurvePoint.from_dict(am_i_cited_eshop_ltv_curve_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


