# AmICitedEshopPaymentMapResponse

One mapped payment method.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**payment_method_raw** | **str** |  | 
**payment_method_kind** | **str** |  | 
**suggested_kind** | **str** | What the method&#39;s name suggests it is, on an unmapped row only. Never stored: the operator confirms it by saving the kind. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_payment_map_response import AmICitedEshopPaymentMapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPaymentMapResponse from a JSON string
am_i_cited_eshop_payment_map_response_instance = AmICitedEshopPaymentMapResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPaymentMapResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_payment_map_response_dict = am_i_cited_eshop_payment_map_response_instance.to_dict()
# create an instance of AmICitedEshopPaymentMapResponse from a dict
am_i_cited_eshop_payment_map_response_from_dict = AmICitedEshopPaymentMapResponse.from_dict(am_i_cited_eshop_payment_map_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


