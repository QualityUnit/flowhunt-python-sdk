# MetaScalingMarginalCacResponse

What the additional customers between two tiers cost, not the average.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_tier** | **str** |  | 
**to_tier** | **str** |  | 
**incremental_spend_micros** | **float** |  | 
**incremental_new_customers** | **float** |  | 
**marginal_cac_micros** | **float** |  | 
**unavailable_reason** | **str** |  | 
**is_representative** | **bool** |  | 

## Example

```python
from flowhunt.models.meta_scaling_marginal_cac_response import MetaScalingMarginalCacResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingMarginalCacResponse from a JSON string
meta_scaling_marginal_cac_response_instance = MetaScalingMarginalCacResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingMarginalCacResponse.to_json())

# convert the object into a dict
meta_scaling_marginal_cac_response_dict = meta_scaling_marginal_cac_response_instance.to_dict()
# create an instance of MetaScalingMarginalCacResponse from a dict
meta_scaling_marginal_cac_response_from_dict = MetaScalingMarginalCacResponse.from_dict(meta_scaling_marginal_cac_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


