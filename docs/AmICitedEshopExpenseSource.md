# AmICitedEshopExpenseSource

The observed line and revenue share behind one cost source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**line_count** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**line_share** | **float** |  | 
**revenue_share** | **float** |  | 
**has_confidence** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_expense_source import AmICitedEshopExpenseSource

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopExpenseSource from a JSON string
am_i_cited_eshop_expense_source_instance = AmICitedEshopExpenseSource.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopExpenseSource.to_json())

# convert the object into a dict
am_i_cited_eshop_expense_source_dict = am_i_cited_eshop_expense_source_instance.to_dict()
# create an instance of AmICitedEshopExpenseSource from a dict
am_i_cited_eshop_expense_source_from_dict = AmICitedEshopExpenseSource.from_dict(am_i_cited_eshop_expense_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


