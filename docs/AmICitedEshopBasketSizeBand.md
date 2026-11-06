# AmICitedEshopBasketSizeBand

How many baskets held this many distinct products.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | **int** |  | 
**baskets** | **int** |  | 
**share** | **float** |  | 
**is_overflow** | **bool** | True for the last band, which has absorbed every wider basket, so the axis label can say &#x60;5+&#x60; rather than &#x60;5&#x60;. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_basket_size_band import AmICitedEshopBasketSizeBand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopBasketSizeBand from a JSON string
am_i_cited_eshop_basket_size_band_instance = AmICitedEshopBasketSizeBand.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopBasketSizeBand.to_json())

# convert the object into a dict
am_i_cited_eshop_basket_size_band_dict = am_i_cited_eshop_basket_size_band_instance.to_dict()
# create an instance of AmICitedEshopBasketSizeBand from a dict
am_i_cited_eshop_basket_size_band_from_dict = AmICitedEshopBasketSizeBand.from_dict(am_i_cited_eshop_basket_size_band_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


