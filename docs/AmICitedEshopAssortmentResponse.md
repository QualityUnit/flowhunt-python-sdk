# AmICitedEshopAssortmentResponse

The assortment group: Pareto ranking, attach-rate pairs, and trends.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pareto** | [**List[AmICitedEshopProductContribution]**](AmICitedEshopProductContribution.md) | Every product that sold in the window, ranked by revenue with ties broken by product key. | 
**pareto_ranked_by** | [**ParetoBasis**](ParetoBasis.md) | Revenue, the measured basis used by the monotonic ABC curve. | 
**catalogue_product_count** | **int** | Every product the Pareto lists plus the products the Products report lists that did not sell in the window, counted once by product key. Never below the length of &#x60;pareto&#x60;. | 
**pairs** | [**List[AmICitedEshopAttachRatePair]**](AmICitedEshopAttachRatePair.md) |  | 
**trends** | [**List[AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend]**](AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.md) |  | 
**currency_code** | **str** |  | 
**attach_rate_pair_limit** | **int** | How many pairs &#x60;pairs&#x60; was capped at, so a truncated list is never mistaken for the whole. | 
**rising_growth_threshold** | **float** | Shown in the UI, so the rising/falling split is stated rather than implied. | 
**falling_growth_threshold** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_assortment_response import AmICitedEshopAssortmentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopAssortmentResponse from a JSON string
am_i_cited_eshop_assortment_response_instance = AmICitedEshopAssortmentResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopAssortmentResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_assortment_response_dict = am_i_cited_eshop_assortment_response_instance.to_dict()
# create an instance of AmICitedEshopAssortmentResponse from a dict
am_i_cited_eshop_assortment_response_from_dict = AmICitedEshopAssortmentResponse.from_dict(am_i_cited_eshop_assortment_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


