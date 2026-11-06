# MetaScalingStepResponse

One material spend increase, and what followed it.  `status` says whether the step can be judged at all: a step whose follow-up window has not elapsed is `too_recent`, not a step that achieved nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step_date** | **date** |  | 
**before_spend_micros** | **float** |  | 
**after_spend_micros** | **float** |  | 
**spend_change_ratio** | **float** |  | 
**history_days** | **int** |  | 
**followup_days** | **int** |  | 
**before_realized_orders_per_day** | **float** |  | 
**after_realized_orders_per_day** | **float** |  | 
**before_new_customers_per_day** | **float** |  | 
**after_new_customers_per_day** | **float** |  | 
**realized_order_change** | **float** |  | 
**new_customer_change** | **float** |  | 
**status** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_step_response import MetaScalingStepResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingStepResponse from a JSON string
meta_scaling_step_response_instance = MetaScalingStepResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingStepResponse.to_json())

# convert the object into a dict
meta_scaling_step_response_dict = meta_scaling_step_response_instance.to_dict()
# create an instance of MetaScalingStepResponse from a dict
meta_scaling_step_response_from_dict = MetaScalingStepResponse.from_dict(meta_scaling_step_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


