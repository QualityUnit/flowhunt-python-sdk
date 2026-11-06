# AmICitedEshopCostInputsResponse

One cost-input period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **date** |  | 
**effective_to** | **date** |  | 
**packaging_cost_per_order_micros** | **int** |  | 
**shipping_net_per_order_micros** | **int** |  | 
**shipping_net_per_order_by_country** | **Dict[str, int]** |  | 
**fixed_monthly_overhead_micros** | **int** |  | 
**payment_fee_pct** | **str** |  | 
**missing_cost_margin_pct** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cost_inputs_response import AmICitedEshopCostInputsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCostInputsResponse from a JSON string
am_i_cited_eshop_cost_inputs_response_instance = AmICitedEshopCostInputsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCostInputsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_cost_inputs_response_dict = am_i_cited_eshop_cost_inputs_response_instance.to_dict()
# create an instance of AmICitedEshopCostInputsResponse from a dict
am_i_cited_eshop_cost_inputs_response_from_dict = AmICitedEshopCostInputsResponse.from_dict(am_i_cited_eshop_cost_inputs_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


