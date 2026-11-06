# MetaScalingCustomerValueResponse

What customers first seen in a tier were worth, at equal cohort age.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier** | **str** |  | 
**customer_count** | **int** |  | 
**maturity_months** | **int** |  | 
**contribution_ltv_micros** | **float** |  | 
**unavailable_reason** | **str** |  | 
**is_representative** | **bool** |  | 

## Example

```python
from flowhunt.models.meta_scaling_customer_value_response import MetaScalingCustomerValueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingCustomerValueResponse from a JSON string
meta_scaling_customer_value_response_instance = MetaScalingCustomerValueResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingCustomerValueResponse.to_json())

# convert the object into a dict
meta_scaling_customer_value_response_dict = meta_scaling_customer_value_response_instance.to_dict()
# create an instance of MetaScalingCustomerValueResponse from a dict
meta_scaling_customer_value_response_from_dict = MetaScalingCustomerValueResponse.from_dict(meta_scaling_customer_value_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


