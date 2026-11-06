# AmICitedEshopLtvByOrders

Customers grouped by how many orders they have placed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orders** | **int** |  | 
**customers** | **int** |  | 
**ltv_micros** | **float** |  | 
**contribution_per_customer_micros** | **float** |  | 
**lifespan_days** | **float** | How long this bucket&#39;s customers have been customers. Carried because it is the confound: a ten-order customer is worth more partly for ordering ten times and partly for having been around long enough to. | 
**is_capped** | **bool** | True for the folded tail. A customer with forty orders and one with eleven are the same finding. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_by_orders import AmICitedEshopLtvByOrders

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvByOrders from a JSON string
am_i_cited_eshop_ltv_by_orders_instance = AmICitedEshopLtvByOrders.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvByOrders.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_by_orders_dict = am_i_cited_eshop_ltv_by_orders_instance.to_dict()
# create an instance of AmICitedEshopLtvByOrders from a dict
am_i_cited_eshop_ltv_by_orders_from_dict = AmICitedEshopLtvByOrders.from_dict(am_i_cited_eshop_ltv_by_orders_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


