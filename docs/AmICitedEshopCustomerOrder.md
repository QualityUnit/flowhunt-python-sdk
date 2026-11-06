# AmICitedEshopCustomerOrder

One order, as the platform reported it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_date** | **date** |  | 
**order_id** | **str** |  | 
**order_status_raw** | **str** |  | 
**payment_method_raw** | **str** |  | 
**shipping_carrier** | **str** |  | 
**customer_country** | **str** |  | 
**customer_city** | **str** |  | 
**item_line_count** | **int** |  | 
**unit_count** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**discount_micros** | **int** |  | 
**payment_fee_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_order import AmICitedEshopCustomerOrder

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerOrder from a JSON string
am_i_cited_eshop_customer_order_instance = AmICitedEshopCustomerOrder.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerOrder.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_order_dict = am_i_cited_eshop_customer_order_instance.to_dict()
# create an instance of AmICitedEshopCustomerOrder from a dict
am_i_cited_eshop_customer_order_from_dict = AmICitedEshopCustomerOrder.from_dict(am_i_cited_eshop_customer_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


