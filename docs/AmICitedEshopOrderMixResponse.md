# AmICitedEshopOrderMixResponse

How orders divide by status, buyer type, sequence and channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**statuses** | [**List[AmICitedEshopOrderStatus]**](AmICitedEshopOrderStatus.md) |  | 
**comparison_statuses** | [**List[AmICitedEshopOrderStatus]**](AmICitedEshopOrderStatus.md) | The same status table over the baseline window, empty when the reader turned comparison off. Match rows on &#x60;order_status_raw&#x60;; a status missing here is new in this window. | [optional] 
**buyer_types** | [**List[AmICitedEshopBuyerType]**](AmICitedEshopBuyerType.md) |  | 
**sequence** | [**List[AmICitedEshopOrderSequence]**](AmICitedEshopOrderSequence.md) |  | 
**expense_source_by_month** | [**List[AmICitedEshopExpenseSourceMonth]**](AmICitedEshopExpenseSourceMonth.md) |  | 
**covered_micros** | **int** |  | 
**assumed_micros** | **int** |  | 
**covered_share** | **float** | Null when nothing sold: no revenue is not zero coverage. | 
**payment_methods** | [**List[AmICitedEshopPaymentMethod]**](AmICitedEshopPaymentMethod.md) |  | 
**currencies** | [**List[AmICitedEshopCurrency]**](AmICitedEshopCurrency.md) |  | 
**carriers** | [**List[AmICitedEshopCarrier]**](AmICitedEshopCarrier.md) |  | 
**refund_proxy_by_month** | [**List[AmICitedEshopRefundProxyMonth]**](AmICitedEshopRefundProxyMonth.md) |  | 
**currency_code** | **str** |  | 
**min_orders_for_confidence** | **int** | Shown in the UI, so the B2B/B2C confidence guardrail is stated rather than implied. | 
**stuck_after_days** | **int** | How many days an open order waits before it counts as stuck, measured to the end of the window. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_order_mix_response import AmICitedEshopOrderMixResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopOrderMixResponse from a JSON string
am_i_cited_eshop_order_mix_response_instance = AmICitedEshopOrderMixResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopOrderMixResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_order_mix_response_dict = am_i_cited_eshop_order_mix_response_instance.to_dict()
# create an instance of AmICitedEshopOrderMixResponse from a dict
am_i_cited_eshop_order_mix_response_from_dict = AmICitedEshopOrderMixResponse.from_dict(am_i_cited_eshop_order_mix_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


