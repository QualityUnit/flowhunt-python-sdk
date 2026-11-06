# AmICitedEshopExpenseSourceMonth

One month's split of measured against assumed revenue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **date** |  | 
**covered_micros** | **int** |  | 
**assumed_micros** | **int** |  | 
**covered_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_expense_source_month import AmICitedEshopExpenseSourceMonth

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopExpenseSourceMonth from a JSON string
am_i_cited_eshop_expense_source_month_instance = AmICitedEshopExpenseSourceMonth.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopExpenseSourceMonth.to_json())

# convert the object into a dict
am_i_cited_eshop_expense_source_month_dict = am_i_cited_eshop_expense_source_month_instance.to_dict()
# create an instance of AmICitedEshopExpenseSourceMonth from a dict
am_i_cited_eshop_expense_source_month_from_dict = AmICitedEshopExpenseSourceMonth.from_dict(am_i_cited_eshop_expense_source_month_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


