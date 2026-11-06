# AmICitedEshopReconciliationResponse

Date-range reconciliation; currencies are intentionally never combined.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currencies** | [**List[AmICitedEshopReconciliationCurrencyResponse]**](AmICitedEshopReconciliationCurrencyResponse.md) |  | 
**channels** | [**List[AmICitedEshopReconciliationChannelResponse]**](AmICitedEshopReconciliationChannelResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_reconciliation_response import AmICitedEshopReconciliationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopReconciliationResponse from a JSON string
am_i_cited_eshop_reconciliation_response_instance = AmICitedEshopReconciliationResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopReconciliationResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_reconciliation_response_dict = am_i_cited_eshop_reconciliation_response_instance.to_dict()
# create an instance of AmICitedEshopReconciliationResponse from a dict
am_i_cited_eshop_reconciliation_response_from_dict = AmICitedEshopReconciliationResponse.from_dict(am_i_cited_eshop_reconciliation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


