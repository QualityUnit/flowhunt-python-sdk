# AmICitedEshopCurrency

One currency the shop was paid in, on both sides of the conversion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** | In the domain&#39;s reporting currency, so rows are comparable to each other. | 
**original_total_micros** | **int** | In this row&#39;s own currency, so it reconciles against the shop&#39;s books and is NOT comparable across rows. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_currency import AmICitedEshopCurrency

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCurrency from a JSON string
am_i_cited_eshop_currency_instance = AmICitedEshopCurrency.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCurrency.to_json())

# convert the object into a dict
am_i_cited_eshop_currency_dict = am_i_cited_eshop_currency_instance.to_dict()
# create an instance of AmICitedEshopCurrency from a dict
am_i_cited_eshop_currency_from_dict = AmICitedEshopCurrency.from_dict(am_i_cited_eshop_currency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


