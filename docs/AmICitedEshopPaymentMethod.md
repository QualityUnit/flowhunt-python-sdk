# AmICitedEshopPaymentMethod

One of a shop's own payment method names, and what it costs to accept.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_method_raw** | **str** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**avg_payment_fee_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_payment_method import AmICitedEshopPaymentMethod

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPaymentMethod from a JSON string
am_i_cited_eshop_payment_method_instance = AmICitedEshopPaymentMethod.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPaymentMethod.to_json())

# convert the object into a dict
am_i_cited_eshop_payment_method_dict = am_i_cited_eshop_payment_method_instance.to_dict()
# create an instance of AmICitedEshopPaymentMethod from a dict
am_i_cited_eshop_payment_method_from_dict = AmICitedEshopPaymentMethod.from_dict(am_i_cited_eshop_payment_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


