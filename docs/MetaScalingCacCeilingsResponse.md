# MetaScalingCacCeilingsResponse

Buffered 90-day CAC and absolute 180-day contribution ceilings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**safe_cac_micros** | **float** |  | 
**safe_mature_customer_count** | **int** |  | 
**safe_maturity_months** | **int** |  | 
**safe_unavailable_reason** | **str** |  | 
**absolute_ceiling_micros** | **float** |  | 
**absolute_mature_customer_count** | **int** |  | 
**absolute_maturity_months** | **int** |  | 
**absolute_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_cac_ceilings_response import MetaScalingCacCeilingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingCacCeilingsResponse from a JSON string
meta_scaling_cac_ceilings_response_instance = MetaScalingCacCeilingsResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingCacCeilingsResponse.to_json())

# convert the object into a dict
meta_scaling_cac_ceilings_response_dict = meta_scaling_cac_ceilings_response_instance.to_dict()
# create an instance of MetaScalingCacCeilingsResponse from a dict
meta_scaling_cac_ceilings_response_from_dict = MetaScalingCacCeilingsResponse.from_dict(meta_scaling_cac_ceilings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


