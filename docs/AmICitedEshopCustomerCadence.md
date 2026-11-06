# AmICitedEshopCustomerCadence

How often this customer comes back, and when they are next due.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**median_gap_days** | **float** | The typical gap, and what the expectation is built on: one two-year return drags a mean past every gap that actually happened. | 
**mean_gap_days** | **float** | The arithmetic average, carried beside the median because the two disagreeing is the finding -- a mean far above the median means a long absence sits in this customer&#39;s history. | 
**shortest_gap_days** | **int** |  | 
**longest_gap_days** | **int** |  | 
**expected_next_order_date** | **date** | Their last order plus their typical gap. An expectation from their own rhythm, not a forecast. | 
**days_until_expected** | **int** | Signed: negative is overdue by that many days. One field rather than two, so a caller cannot render &#39;due in&#39; for a customer who is late. | 
**is_overdue** | **bool** | Null when there are too few orders to have a rhythm. A customer who bought once is not overdue. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_cadence import AmICitedEshopCustomerCadence

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerCadence from a JSON string
am_i_cited_eshop_customer_cadence_instance = AmICitedEshopCustomerCadence.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerCadence.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_cadence_dict = am_i_cited_eshop_customer_cadence_instance.to_dict()
# create an instance of AmICitedEshopCustomerCadence from a dict
am_i_cited_eshop_customer_cadence_from_dict = AmICitedEshopCustomerCadence.from_dict(am_i_cited_eshop_customer_cadence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


