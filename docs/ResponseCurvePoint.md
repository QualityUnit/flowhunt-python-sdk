# ResponseCurvePoint

Posterior channel outcome at one fitted spend multiplier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**multiplier** | **float** |  | 
**incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | 

## Example

```python
from flowhunt.models.response_curve_point import ResponseCurvePoint

# TODO update the JSON string below
json = "{}"
# create an instance of ResponseCurvePoint from a JSON string
response_curve_point_instance = ResponseCurvePoint.from_json(json)
# print the JSON string representation of the object
print(ResponseCurvePoint.to_json())

# convert the object into a dict
response_curve_point_dict = response_curve_point_instance.to_dict()
# create an instance of ResponseCurvePoint from a dict
response_curve_point_from_dict = ResponseCurvePoint.from_dict(response_curve_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


