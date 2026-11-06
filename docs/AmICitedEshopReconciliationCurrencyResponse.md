# AmICitedEshopReconciliationCurrencyResponse

Distinct shop orders and shop revenue for one currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** |  | 
**matched_orders** | **int** |  | 
**matched_revenue_micros** | **int** |  | 
**unmatched_orders** | **int** |  | 
**unmatched_revenue_micros** | **int** |  | 
**total_orders** | **int** |  | 
**total_revenue_micros** | **int** |  | 
**matched_revenue_share** | **float** |  | 
**unmatched_revenue_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_reconciliation_currency_response import AmICitedEshopReconciliationCurrencyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopReconciliationCurrencyResponse from a JSON string
am_i_cited_eshop_reconciliation_currency_response_instance = AmICitedEshopReconciliationCurrencyResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopReconciliationCurrencyResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_reconciliation_currency_response_dict = am_i_cited_eshop_reconciliation_currency_response_instance.to_dict()
# create an instance of AmICitedEshopReconciliationCurrencyResponse from a dict
am_i_cited_eshop_reconciliation_currency_response_from_dict = AmICitedEshopReconciliationCurrencyResponse.from_dict(am_i_cited_eshop_reconciliation_currency_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


