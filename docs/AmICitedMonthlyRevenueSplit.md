# AmICitedMonthlyRevenueSplit

One calendar month's revenue and orders, split by new vs returning.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **date** |  | 
**new_customer_revenue_micros** | **int** |  | 
**new_customer_orders** | **int** |  | 
**returning_customer_revenue_micros** | **int** |  | 
**returning_customer_orders** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_monthly_revenue_split import AmICitedMonthlyRevenueSplit

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonthlyRevenueSplit from a JSON string
am_i_cited_monthly_revenue_split_instance = AmICitedMonthlyRevenueSplit.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonthlyRevenueSplit.to_json())

# convert the object into a dict
am_i_cited_monthly_revenue_split_dict = am_i_cited_monthly_revenue_split_instance.to_dict()
# create an instance of AmICitedMonthlyRevenueSplit from a dict
am_i_cited_monthly_revenue_split_from_dict = AmICitedMonthlyRevenueSplit.from_dict(am_i_cited_monthly_revenue_split_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


