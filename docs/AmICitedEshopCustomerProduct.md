# AmICitedEshopCustomerProduct

One product this customer buys, across all their orders.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**sku** | **str** |  | 
**orders** | **int** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_product import AmICitedEshopCustomerProduct

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerProduct from a JSON string
am_i_cited_eshop_customer_product_instance = AmICitedEshopCustomerProduct.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerProduct.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_product_dict = am_i_cited_eshop_customer_product_instance.to_dict()
# create an instance of AmICitedEshopCustomerProduct from a dict
am_i_cited_eshop_customer_product_from_dict = AmICitedEshopCustomerProduct.from_dict(am_i_cited_eshop_customer_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


