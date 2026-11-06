# AmICitedEshopLedgerResponse

One page of the ledger, and how many days the window holds.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | [**List[AmICitedEshopLedgerRow]**](AmICitedEshopLedgerRow.md) |  | 
**total_days** | **int** | Days in the window, so a client can page without guessing. | 
**currency_code** | **str** |  | 
**lifecycle_proxy** | [**List[AmICitedEshopLifecycleProxy]**](AmICitedEshopLifecycleProxy.md) |  | [optional] 
**buyer_unit_economics** | [**List[AmICitedEshopBuyerUnitEconomics]**](AmICitedEshopBuyerUnitEconomics.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ledger_response import AmICitedEshopLedgerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLedgerResponse from a JSON string
am_i_cited_eshop_ledger_response_instance = AmICitedEshopLedgerResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLedgerResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_ledger_response_dict = am_i_cited_eshop_ledger_response_instance.to_dict()
# create an instance of AmICitedEshopLedgerResponse from a dict
am_i_cited_eshop_ledger_response_from_dict = AmICitedEshopLedgerResponse.from_dict(am_i_cited_eshop_ledger_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


