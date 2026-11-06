# AmICitedEshopOrderStatus

One raw status: what it means, and how much of the window it explains.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_status_raw** | **str** |  | 
**classification** | **str** | realized, cancelled, not_realized (mapped and uncancelled, but the payment/state matrix still counts no revenue -- a rejected payment is the case that named this), mixed (this status earns on some orders and not others, because realization also depends on the payment kind), or unclassified when the operator has not mapped this status yet. Never realized by default. | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**realized_orders** | **int** |  | 
**realized_revenue_micros** | **int** |  | 
**orders_share** | **float** |  | 
**revenue_share** | **float** |  | 
**average_age_days** | **float** | Days between an order&#39;s own date and the end of the window, averaged over this status&#39;s orders. The operations reading of the row: forty orders three days old is a queue, forty orders ninety days old is a backlog. None for a status with no orders. | [optional] 
**is_open** | **bool** | Whether orders in this status are still waiting on the shop: uncancelled and pending or paid. Fulfilled, completed, cancelled and unmapped statuses are not open. | 
**stuck_orders** | **int** | Orders placed in the window more than &#x60;stuck_after_days&#x60; days before its end and still in this open status. Always 0 on a status that is not open, and on a window shorter than the threshold. An order placed before the window starts is not counted. | 
**stuck_revenue_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_order_status import AmICitedEshopOrderStatus

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopOrderStatus from a JSON string
am_i_cited_eshop_order_status_instance = AmICitedEshopOrderStatus.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopOrderStatus.to_json())

# convert the object into a dict
am_i_cited_eshop_order_status_dict = am_i_cited_eshop_order_status_instance.to_dict()
# create an instance of AmICitedEshopOrderStatus from a dict
am_i_cited_eshop_order_status_from_dict = AmICitedEshopOrderStatus.from_dict(am_i_cited_eshop_order_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


