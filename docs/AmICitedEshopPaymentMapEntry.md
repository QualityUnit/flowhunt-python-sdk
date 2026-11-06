# AmICitedEshopPaymentMapEntry

What one of a shop's own payment method names is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_method_raw** | **str** |  | 
**payment_method_kind** | [**PaymentMethodKind**](PaymentMethodKind.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_payment_map_entry import AmICitedEshopPaymentMapEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPaymentMapEntry from a JSON string
am_i_cited_eshop_payment_map_entry_instance = AmICitedEshopPaymentMapEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPaymentMapEntry.to_json())

# convert the object into a dict
am_i_cited_eshop_payment_map_entry_dict = am_i_cited_eshop_payment_map_entry_instance.to_dict()
# create an instance of AmICitedEshopPaymentMapEntry from a dict
am_i_cited_eshop_payment_map_entry_from_dict = AmICitedEshopPaymentMapEntry.from_dict(am_i_cited_eshop_payment_map_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


