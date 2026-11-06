# MetaScalingLtvPointResponse

One point on the contribution curve, from mature cohorts only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month_since_first_purchase** | **int** |  | 
**mature_customer_count** | **int** |  | 
**cumulative_contribution_ltv_micros** | **float** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_ltv_point_response import MetaScalingLtvPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingLtvPointResponse from a JSON string
meta_scaling_ltv_point_response_instance = MetaScalingLtvPointResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingLtvPointResponse.to_json())

# convert the object into a dict
meta_scaling_ltv_point_response_dict = meta_scaling_ltv_point_response_instance.to_dict()
# create an instance of MetaScalingLtvPointResponse from a dict
meta_scaling_ltv_point_response_from_dict = MetaScalingLtvPointResponse.from_dict(meta_scaling_ltv_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


