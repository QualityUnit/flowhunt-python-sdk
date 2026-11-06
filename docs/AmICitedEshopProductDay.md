# AmICitedEshopProductDay

One day of the product's story.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**orders** | **int** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**achieved_price_micros** | **float** | Null on a day nothing sold -- never a price divided from zero. | 
**list_price_micros** | **int** | The catalogue price known as of this day, carried forward from the last snapshot taken at or before it. | 
**unit_cost_micros** | **int** | Null where no recorded cost period covers this day. | 
**margin_micros** | **float** | Achieved price less the cost in force -- null, never zero, whenever either side is unknown. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_day import AmICitedEshopProductDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductDay from a JSON string
am_i_cited_eshop_product_day_instance = AmICitedEshopProductDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductDay.to_json())

# convert the object into a dict
am_i_cited_eshop_product_day_dict = am_i_cited_eshop_product_day_instance.to_dict()
# create an instance of AmICitedEshopProductDay from a dict
am_i_cited_eshop_product_day_from_dict = AmICitedEshopProductDay.from_dict(am_i_cited_eshop_product_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


