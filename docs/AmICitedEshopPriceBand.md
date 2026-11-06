# AmICitedEshopPriceBand

One price level the product held, normalized by how long it held it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**low_micros** | **int** |  | 
**high_micros** | **int** |  | 
**days** | **int** |  | 
**units** | **float** |  | 
**units_per_day** | **float** | Units per day *at this band* -- never a total, which would always rank the everyday price top for having more days. | 
**median_units_per_day** | **float** | The overlay step line. Not a fitted regression: this data has not earned a causal read. | 
**gross_profit_per_day_micros** | **float** | Null where no recorded cost covers this band&#39;s days -- never profit computed against an assumed cost. | 
**coupon_unit_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_price_band import AmICitedEshopPriceBand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPriceBand from a JSON string
am_i_cited_eshop_price_band_instance = AmICitedEshopPriceBand.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPriceBand.to_json())

# convert the object into a dict
am_i_cited_eshop_price_band_dict = am_i_cited_eshop_price_band_instance.to_dict()
# create an instance of AmICitedEshopPriceBand from a dict
am_i_cited_eshop_price_band_from_dict = AmICitedEshopPriceBand.from_dict(am_i_cited_eshop_price_band_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


