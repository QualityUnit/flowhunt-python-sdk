# AmICitedSpendReconciliation

Platform-reported spend compared with spend used by the report marts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**is_connected** | **bool** |  | 
**platform_reported_spend_micros** | **int** |  | 
**report_spend_micros** | **int** |  | 
**difference_micros** | **int** |  | 
**reconciles** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_spend_reconciliation import AmICitedSpendReconciliation

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSpendReconciliation from a JSON string
am_i_cited_spend_reconciliation_instance = AmICitedSpendReconciliation.from_json(json)
# print the JSON string representation of the object
print(AmICitedSpendReconciliation.to_json())

# convert the object into a dict
am_i_cited_spend_reconciliation_dict = am_i_cited_spend_reconciliation_instance.to_dict()
# create an instance of AmICitedSpendReconciliation from a dict
am_i_cited_spend_reconciliation_from_dict = AmICitedSpendReconciliation.from_dict(am_i_cited_spend_reconciliation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


