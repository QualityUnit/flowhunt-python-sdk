# AmICitedEshopWeatherResponse

What the weather did to the shop's trade over the window.  Every figure is a revenue-weighted mean over ``places``, so a shop selling into several climates is measured against the sky its revenue stood in rather than one town's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uplifts** | [**List[AmICitedEshopWeatherUplift]**](AmICitedEshopWeatherUplift.md) |  | 
**overlay** | [**List[AmICitedEshopWeatherDay]**](AmICitedEshopWeatherDay.md) |  | 
**correlations** | [**List[AmICitedEshopWeatherCorrelation]**](AmICitedEshopWeatherCorrelation.md) |  | 
**currency_code** | **str** |  | 
**places** | [**List[AmICitedEshopWeatherPlace]**](AmICitedEshopWeatherPlace.md) | The markets read, largest first. Empty when none could be placed, which is the one state with trade and no sky. | [optional] 
**covered_revenue_share** | **float** | Share of the window&#39;s whole revenue those markets carry, 0 to 1. Below one when the tail was left out or a town could not be placed. | [optional] [default to 0.0]
**minimum_paired_days** | **int** | Days an outcome needs before a coefficient is computed at all, so a caller can say why a thin series was not measured. | [optional] [default to 28]

## Example

```python
from flowhunt.models.am_i_cited_eshop_weather_response import AmICitedEshopWeatherResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopWeatherResponse from a JSON string
am_i_cited_eshop_weather_response_instance = AmICitedEshopWeatherResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopWeatherResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_weather_response_dict = am_i_cited_eshop_weather_response_instance.to_dict()
# create an instance of AmICitedEshopWeatherResponse from a dict
am_i_cited_eshop_weather_response_from_dict = AmICitedEshopWeatherResponse.from_dict(am_i_cited_eshop_weather_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


