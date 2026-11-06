# AmICitedEshopCustomerIdentity

Who this customer is now, by pseudonym.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **str** |  | 
**segment** | **str** | Empty when the segment mart has not seen this customer yet -- a customer imported since the last whole-table refresh has orders but no standing. | 
**recency_days** | **int** |  | 
**frequency** | **int** |  | 
**monetary_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**first_order_date** | **date** |  | 
**last_order_date** | **date** |  | 
**first_product_key** | **str** |  | 
**email** | **str** | The mask for an anonymised shop, empty for an order imported before the shop was asked -- three states, not two. | [optional] [default to '']
**name** | **str** | What to title a page with: a company&#39;s own name, or a person&#39;s parts joined. | [optional] [default to '']
**first_name** | **str** |  | [optional] [default to '']
**last_name** | **str** |  | [optional] [default to '']
**aov_micros** | **float** | Null for a customer with no orders: unknown, not free. | 
**contribution_margin** | **float** |  | 
**lifespan_days** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_identity import AmICitedEshopCustomerIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerIdentity from a JSON string
am_i_cited_eshop_customer_identity_instance = AmICitedEshopCustomerIdentity.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerIdentity.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_identity_dict = am_i_cited_eshop_customer_identity_instance.to_dict()
# create an instance of AmICitedEshopCustomerIdentity from a dict
am_i_cited_eshop_customer_identity_from_dict = AmICitedEshopCustomerIdentity.from_dict(am_i_cited_eshop_customer_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


