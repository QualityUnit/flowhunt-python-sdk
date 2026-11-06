# AmICitedEshopGeographyResponse

Market totals for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**List[AmICitedEshopMarket]**](AmICitedEshopMarket.md) |  | 
**cities** | [**List[AmICitedEshopMarket]**](AmICitedEshopMarket.md) |  | 
**regions** | [**List[AmICitedEshopMarket]**](AmICitedEshopMarket.md) | Largest regions by revenue, keyed by country and region. | 
**market_grain** | [**MarketGrain**](MarketGrain.md) | The finest grain where at least one market reaches the order floor: city, else region, else country. | 
**confidence** | [**AmICitedEshopGeographyConfidence**](AmICitedEshopGeographyConfidence.md) |  | 
**currency_code** | **str** |  | 
**min_orders_for_confidence** | **int** | Shown in the UI, so the guardrail is stated rather than implied. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_geography_response import AmICitedEshopGeographyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopGeographyResponse from a JSON string
am_i_cited_eshop_geography_response_instance = AmICitedEshopGeographyResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopGeographyResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_geography_response_dict = am_i_cited_eshop_geography_response_instance.to_dict()
# create an instance of AmICitedEshopGeographyResponse from a dict
am_i_cited_eshop_geography_response_from_dict = AmICitedEshopGeographyResponse.from_dict(am_i_cited_eshop_geography_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


