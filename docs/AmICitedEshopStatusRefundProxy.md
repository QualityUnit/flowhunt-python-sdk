# AmICitedEshopStatusRefundProxy

One monthly order state from the shop's current status map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **date** |  | 
**mapped_status** | **str** |  | 
**orders** | **int** |  | 
**total_orders** | **int** |  | 
**order_share** | **float** |  | 
**has_confidence** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_status_refund_proxy import AmICitedEshopStatusRefundProxy

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopStatusRefundProxy from a JSON string
am_i_cited_eshop_status_refund_proxy_instance = AmICitedEshopStatusRefundProxy.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopStatusRefundProxy.to_json())

# convert the object into a dict
am_i_cited_eshop_status_refund_proxy_dict = am_i_cited_eshop_status_refund_proxy_instance.to_dict()
# create an instance of AmICitedEshopStatusRefundProxy from a dict
am_i_cited_eshop_status_refund_proxy_from_dict = AmICitedEshopStatusRefundProxy.from_dict(am_i_cited_eshop_status_refund_proxy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


