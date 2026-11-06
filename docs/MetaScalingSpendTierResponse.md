# MetaScalingSpendTierResponse

One spend tier, with per-day delivery and the shop outcome beside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier** | **str** |  | 
**min_spend_micros** | **int** |  | 
**max_spend_micros** | **int** |  | 
**average_spend_micros** | **float** |  | 
**observation_days** | **int** |  | 
**is_representative** | **bool** |  | 
**impressions_per_day** | **float** |  | 
**clicks_per_day** | **float** |  | 
**realized_orders_per_day** | **float** |  | 
**new_customers_per_day** | **float** |  | 
**average_order_value_micros** | **float** |  | 

## Example

```python
from flowhunt.models.meta_scaling_spend_tier_response import MetaScalingSpendTierResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingSpendTierResponse from a JSON string
meta_scaling_spend_tier_response_instance = MetaScalingSpendTierResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingSpendTierResponse.to_json())

# convert the object into a dict
meta_scaling_spend_tier_response_dict = meta_scaling_spend_tier_response_instance.to_dict()
# create an instance of MetaScalingSpendTierResponse from a dict
meta_scaling_spend_tier_response_from_dict = MetaScalingSpendTierResponse.from_dict(meta_scaling_spend_tier_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


