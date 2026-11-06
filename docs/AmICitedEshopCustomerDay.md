# AmICitedEshopCustomerDay

One day this customer bought something.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**orders** | **int** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**product_cost_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**refund_net_micros** | **int** |  | 
**order_sequence** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_day import AmICitedEshopCustomerDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerDay from a JSON string
am_i_cited_eshop_customer_day_instance = AmICitedEshopCustomerDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerDay.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_day_dict = am_i_cited_eshop_customer_day_instance.to_dict()
# create an instance of AmICitedEshopCustomerDay from a dict
am_i_cited_eshop_customer_day_from_dict = AmICitedEshopCustomerDay.from_dict(am_i_cited_eshop_customer_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


