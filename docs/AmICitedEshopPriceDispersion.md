# AmICitedEshopPriceDispersion

How much the price moved, unit-weighted, in the currency charged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**mean_micros** | **float** |  | 
**coefficient_of_variation** | **float** |  | 
**min_micros** | **int** |  | 
**p25_micros** | **float** |  | 
**median_micros** | **float** |  | 
**p75_micros** | **float** |  | 
**max_micros** | **int** |  | 
**distinct_price_levels** | **int** | How many distinct prices this product has actually sold at. | 
**across_day_coefficient_of_variation** | **float** | The price moving over time -- promo intensity. | 
**within_day_coefficient_of_variation** | **float** | The same product sold at different prices on one day -- coupon leakage, B2B pricing, quantity breaks, collapsed variants. | 
**days** | **int** |  | 
**units** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_price_dispersion import AmICitedEshopPriceDispersion

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPriceDispersion from a JSON string
am_i_cited_eshop_price_dispersion_instance = AmICitedEshopPriceDispersion.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPriceDispersion.to_json())

# convert the object into a dict
am_i_cited_eshop_price_dispersion_dict = am_i_cited_eshop_price_dispersion_instance.to_dict()
# create an instance of AmICitedEshopPriceDispersion from a dict
am_i_cited_eshop_price_dispersion_from_dict = AmICitedEshopPriceDispersion.from_dict(am_i_cited_eshop_price_dispersion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


