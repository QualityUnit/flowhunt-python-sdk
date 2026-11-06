# AmICitedComparisonAmICitedSpendReconciliation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AmICitedSpendReconciliation**](AmICitedSpendReconciliation.md) |  | 
**previous** | [**AmICitedSpendReconciliation**](AmICitedSpendReconciliation.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_comparison_am_i_cited_spend_reconciliation import AmICitedComparisonAmICitedSpendReconciliation

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedComparisonAmICitedSpendReconciliation from a JSON string
am_i_cited_comparison_am_i_cited_spend_reconciliation_instance = AmICitedComparisonAmICitedSpendReconciliation.from_json(json)
# print the JSON string representation of the object
print(AmICitedComparisonAmICitedSpendReconciliation.to_json())

# convert the object into a dict
am_i_cited_comparison_am_i_cited_spend_reconciliation_dict = am_i_cited_comparison_am_i_cited_spend_reconciliation_instance.to_dict()
# create an instance of AmICitedComparisonAmICitedSpendReconciliation from a dict
am_i_cited_comparison_am_i_cited_spend_reconciliation_from_dict = AmICitedComparisonAmICitedSpendReconciliation.from_dict(am_i_cited_comparison_am_i_cited_spend_reconciliation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


