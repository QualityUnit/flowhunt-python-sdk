# AmICitedEshopWeatherCorrelation

How one weather measure moved with one outcome, over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attribute** | [**WeatherAttribute**](WeatherAttribute.md) |  | 
**outcome** | [**TradeOutcome**](TradeOutcome.md) |  | 
**paired_days** | **int** |  | 
**coefficient** | **float** | Pearson r against the weekday-adjusted outcome; null when the sample is too small or the series never varied. | 
**is_significant** | **bool** | Whether it clears what a sample this size produces by chance. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_weather_correlation import AmICitedEshopWeatherCorrelation

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopWeatherCorrelation from a JSON string
am_i_cited_eshop_weather_correlation_instance = AmICitedEshopWeatherCorrelation.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopWeatherCorrelation.to_json())

# convert the object into a dict
am_i_cited_eshop_weather_correlation_dict = am_i_cited_eshop_weather_correlation_instance.to_dict()
# create an instance of AmICitedEshopWeatherCorrelation from a dict
am_i_cited_eshop_weather_correlation_from_dict = AmICitedEshopWeatherCorrelation.from_dict(am_i_cited_eshop_weather_correlation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


