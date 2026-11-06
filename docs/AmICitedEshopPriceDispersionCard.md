# AmICitedEshopPriceDispersionCard

The dispersion card: a statistic, or the reason there is not one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dispersion** | [**AmICitedEshopPriceDispersion**](AmICitedEshopPriceDispersion.md) |  | 
**gap** | **str** | Why no statistic was formed: no_sales, multi_currency, too_few_observations or no_price_variation. Null when one was. | 
**currency_codes** | **List[str]** |  | 
**variant_count** | **int** |  | 
**coupon_unit_share** | **float** |  | 
**b2b_unit_share** | **float** |  | 
**is_fx_contaminated** | **bool** | Sold in more than one currency, so dispersion would measure the FX market rather than a pricing decision. | 
**is_variant_collapsed** | **bool** | More than one variant under this product_key, so dispersion measures the variant mix. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_price_dispersion_card import AmICitedEshopPriceDispersionCard

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPriceDispersionCard from a JSON string
am_i_cited_eshop_price_dispersion_card_instance = AmICitedEshopPriceDispersionCard.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPriceDispersionCard.to_json())

# convert the object into a dict
am_i_cited_eshop_price_dispersion_card_dict = am_i_cited_eshop_price_dispersion_card_instance.to_dict()
# create an instance of AmICitedEshopPriceDispersionCard from a dict
am_i_cited_eshop_price_dispersion_card_from_dict = AmICitedEshopPriceDispersionCard.from_dict(am_i_cited_eshop_price_dispersion_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


