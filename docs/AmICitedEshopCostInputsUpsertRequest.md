# AmICitedEshopCostInputsUpsertRequest

The per-order and per-month costs in force over one period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **date** |  | 
**effective_to** | **date** | Exclusive. Null means this period is the one in force. | [optional] 
**packaging_cost_per_order_micros** | **int** |  | 
**shipping_net_per_order_micros** | **int** | Signed, and negative for most shops: delivery charged rarely covers what the carrier bills, and the gap is a real cost per order. | 
**shipping_net_per_order_by_country** | **Dict[str, int]** | Optional net shipping per order for single countries, signed like shipping_net_per_order_micros, which still applies everywhere else. Keys are the country exactly as the geography report shows it. Omit it to keep the period&#39;s saved figures; send {} to clear them. | [optional] 
**fixed_monthly_overhead_micros** | **int** | Monthly, not daily. The mart allocates it across the month&#39;s real day count so a 28-day and a 31-day month stay comparable. | 
**payment_fee_pct** | [**PaymentFeePct**](PaymentFeePct.md) |  | 
**missing_cost_margin_pct** | [**MissingCostMarginPct**](MissingCostMarginPct.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cost_inputs_upsert_request import AmICitedEshopCostInputsUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCostInputsUpsertRequest from a JSON string
am_i_cited_eshop_cost_inputs_upsert_request_instance = AmICitedEshopCostInputsUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCostInputsUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_cost_inputs_upsert_request_dict = am_i_cited_eshop_cost_inputs_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopCostInputsUpsertRequest from a dict
am_i_cited_eshop_cost_inputs_upsert_request_from_dict = AmICitedEshopCostInputsUpsertRequest.from_dict(am_i_cited_eshop_cost_inputs_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


