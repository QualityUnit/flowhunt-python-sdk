# AmICitedEshopRefundProxyMonth

One month's share of orders sitting in a cancelled status.  A proxy, not a refund rate: this platform reports no credit notes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **date** |  | 
**orders** | **int** |  | 
**cancelled_orders** | **int** |  | 
**cancelled_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_refund_proxy_month import AmICitedEshopRefundProxyMonth

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopRefundProxyMonth from a JSON string
am_i_cited_eshop_refund_proxy_month_instance = AmICitedEshopRefundProxyMonth.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopRefundProxyMonth.to_json())

# convert the object into a dict
am_i_cited_eshop_refund_proxy_month_dict = am_i_cited_eshop_refund_proxy_month_instance.to_dict()
# create an instance of AmICitedEshopRefundProxyMonth from a dict
am_i_cited_eshop_refund_proxy_month_from_dict = AmICitedEshopRefundProxyMonth.from_dict(am_i_cited_eshop_refund_proxy_month_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


