# AmICitedEshopPriceStudy

Every line-level price view for one product, refusals included.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dispersion** | [**AmICitedEshopPriceDispersionCard**](AmICitedEshopPriceDispersionCard.md) |  | 
**currency_code** | **str** | The currency every price figure here is stated in -- the one the shop charged, never the reporting currency. Null when the product sold in more than one, which is when there is nothing to label. | 
**bands** | [**List[AmICitedEshopPriceBand]**](AmICitedEshopPriceBand.md) |  | 
**profit_max_band_index** | **int** | The band to highlight. Profit-max rather than volume-max: a shop that cuts price and sells more can lose money doing it. | 
**volume_max_band_index** | **int** |  | 
**steps** | [**List[AmICitedEshopPriceStep]**](AmICitedEshopPriceStep.md) |  | 
**elasticity** | [**AmICitedEshopPriceElasticity**](AmICitedEshopPriceElasticity.md) |  | 
**elasticity_gap** | **str** | Why no slope was fitted. Null when one was. | 
**lookback_days** | **int** | How far back this study reads, independent of the report header&#39;s window. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_price_study import AmICitedEshopPriceStudy

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPriceStudy from a JSON string
am_i_cited_eshop_price_study_instance = AmICitedEshopPriceStudy.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPriceStudy.to_json())

# convert the object into a dict
am_i_cited_eshop_price_study_dict = am_i_cited_eshop_price_study_instance.to_dict()
# create an instance of AmICitedEshopPriceStudy from a dict
am_i_cited_eshop_price_study_from_dict = AmICitedEshopPriceStudy.from_dict(am_i_cited_eshop_price_study_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


