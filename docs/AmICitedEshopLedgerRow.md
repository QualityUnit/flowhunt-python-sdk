# AmICitedEshopLedgerRow

One day of the ledger.  Money stays in integer micros all the way to the client, which formats it once. Every layer that converts to a float rounds a little more off the same figure, and a ledger that does not add up is worse than no ledger.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**orders** | **int** |  | 
**realized_orders** | **int** |  | 
**cancelled_orders** | **int** |  | 
**units** | **float** |  | 
**item_lines** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**revenue_gross_micros** | **int** |  | 
**discount_micros** | **int** |  | 
**refund_net_micros** | **int** |  | 
**refund_fulfillment_cost_micros** | **int** |  | 
**product_cost_micros** | **int** |  | 
**packaging_cost_micros** | **int** |  | 
**shipping_net_cost_micros** | **int** |  | 
**payment_fee_micros** | **int** |  | 
**ad_spend_micros** | **int** |  | 
**fixed_overhead_micros** | **int** |  | 
**custom_cost_micros** | **int** |  | 
**cm1_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**cm3_micros** | **int** |  | 
**company_profit_micros** | **int** |  | 
**cost_covered_revenue_micros** | **int** | Goods revenue whose purchase cost was measured on the order line. | 
**cost_estimated_revenue_micros** | **int** | Goods revenue whose purchase cost was estimated from a cost price. | 
**cost_missing_revenue_micros** | **int** | Goods revenue with no purchase cost at all. | 
**cost_assumed_revenue_micros** | **int** | Revenue whose purchase cost was the assumed margin. Above zero, the day&#39;s product cost, contribution and profit are estimates. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ledger_row import AmICitedEshopLedgerRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLedgerRow from a JSON string
am_i_cited_eshop_ledger_row_instance = AmICitedEshopLedgerRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLedgerRow.to_json())

# convert the object into a dict
am_i_cited_eshop_ledger_row_dict = am_i_cited_eshop_ledger_row_instance.to_dict()
# create an instance of AmICitedEshopLedgerRow from a dict
am_i_cited_eshop_ledger_row_from_dict = AmICitedEshopLedgerRow.from_dict(am_i_cited_eshop_ledger_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


