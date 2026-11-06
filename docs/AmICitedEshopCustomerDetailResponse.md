# AmICitedEshopCustomerDetailResponse

One customer's whole story.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity** | [**AmICitedEshopCustomerIdentity**](AmICitedEshopCustomerIdentity.md) |  | 
**ranking** | [**AmICitedEshopCustomerRanking**](AmICitedEshopCustomerRanking.md) |  | 
**cadence** | [**AmICitedEshopCustomerCadence**](AmICitedEshopCustomerCadence.md) |  | 
**days** | [**List[AmICitedEshopCustomerDay]**](AmICitedEshopCustomerDay.md) |  | 
**orders** | [**List[AmICitedEshopCustomerOrder]**](AmICitedEshopCustomerOrder.md) |  | 
**products** | [**List[AmICitedEshopCustomerProduct]**](AmICitedEshopCustomerProduct.md) |  | 
**payment_habits** | [**List[AmICitedEshopCustomerHabit]**](AmICitedEshopCustomerHabit.md) |  | 
**carrier_habits** | [**List[AmICitedEshopCustomerHabit]**](AmICitedEshopCustomerHabit.md) |  | 
**country_habits** | [**List[AmICitedEshopCustomerHabit]**](AmICitedEshopCustomerHabit.md) |  | 
**currency_code** | **str** |  | 
**order_limit** | **int** | Maximum orders carried in this page. | 
**order_offset** | **int** | Orders skipped before this page. | 
**order_total** | **int** | All matching orders across every page. | 
**product_limit** | **int** | Maximum products carried in this page. | 
**product_offset** | **int** | Products skipped before this page. | 
**product_total** | **int** | All matching products across every page. | 
**min_orders_for_cadence** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_detail_response import AmICitedEshopCustomerDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerDetailResponse from a JSON string
am_i_cited_eshop_customer_detail_response_instance = AmICitedEshopCustomerDetailResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerDetailResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_detail_response_dict = am_i_cited_eshop_customer_detail_response_instance.to_dict()
# create an instance of AmICitedEshopCustomerDetailResponse from a dict
am_i_cited_eshop_customer_detail_response_from_dict = AmICitedEshopCustomerDetailResponse.from_dict(am_i_cited_eshop_customer_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


