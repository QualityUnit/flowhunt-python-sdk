# AmICitedEshopProductDetailResponse

One product's identity, day-by-day story and cost history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity** | [**AmICitedEshopProductIdentity**](AmICitedEshopProductIdentity.md) |  | 
**days** | [**List[AmICitedEshopProductDay]**](AmICitedEshopProductDay.md) |  | 
**cost_periods** | [**List[AmICitedEshopCostPeriod]**](AmICitedEshopCostPeriod.md) |  | 
**currency_code** | **str** |  | 
**has_recorded_cost** | **bool** | False means no purchase cost has ever been recorded for this product -- every margin below is unknown, not zero. | 
**trend** | [**AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  | 
**price_study** | [**AmICitedEshopPriceStudy**](AmICitedEshopPriceStudy.md) | Dispersion, price bands and price steps, read at the line level over their own long lookback rather than this window. | 
**partners** | [**List[AmICitedEshopProductPartner]**](AmICitedEshopProductPartner.md) | What this product is bought with, strongest lift first. Empty when no pairing of it reaches the floor, which is the common case for a product in a wide catalogue. | [optional] 
**partner_baskets** | **int** | Orders holding this product at all. The denominator of every attach rate above. | [optional] [default to 0]
**partner_min_baskets** | **int** | Orders a pairing had to reach to appear here, stated so a missing partner is not mistaken for a partner never bought together. | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_detail_response import AmICitedEshopProductDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductDetailResponse from a JSON string
am_i_cited_eshop_product_detail_response_instance = AmICitedEshopProductDetailResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductDetailResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_detail_response_dict = am_i_cited_eshop_product_detail_response_instance.to_dict()
# create an instance of AmICitedEshopProductDetailResponse from a dict
am_i_cited_eshop_product_detail_response_from_dict = AmICitedEshopProductDetailResponse.from_dict(am_i_cited_eshop_product_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


