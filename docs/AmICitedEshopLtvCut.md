# AmICitedEshopLtvCut

One value of one attribute, and what those customers are worth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **str** | country, channel, acquisition_source, buyer_type, first_order_size, first_product, first_category or first_brand — how the customer arrived, never how they were valued. acquisition_source is the first order&#39;s campaign source (UTM); not_recorded when the order carries none. | 
**value** | **str** |  | 
**customers** | **int** |  | 
**ltv_micros** | **float** | Revenue per customer to date: everything they have spent so far, not a projection. | 
**contribution_per_customer_micros** | **float** |  | 
**orders_per_customer** | **float** |  | 
**has_enough_data** | **bool** | False below the shared observation floor: a figure behind a handful of customers is an anecdote. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_cut import AmICitedEshopLtvCut

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvCut from a JSON string
am_i_cited_eshop_ltv_cut_instance = AmICitedEshopLtvCut.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvCut.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_cut_dict = am_i_cited_eshop_ltv_cut_instance.to_dict()
# create an instance of AmICitedEshopLtvCut from a dict
am_i_cited_eshop_ltv_cut_from_dict = AmICitedEshopLtvCut.from_dict(am_i_cited_eshop_ltv_cut_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


