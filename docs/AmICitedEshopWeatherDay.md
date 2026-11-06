# AmICitedEshopWeatherDay

One day of the overlay: what the sky did and what the shop took.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** |  | 
**bucket** | [**WeatherBucket**](WeatherBucket.md) |  | 
**severity** | **float** | Adverse measures as shares of their own thresholds, summed; 0 is calm and dry. | 
**temperature_mean_c** | **float** |  | 
**temperature_max_c** | **float** |  | 
**apparent_temperature_c** | **float** |  | 
**precipitation_mm** | **float** |  | 
**snowfall_cm** | **float** |  | 
**wind_max_kmh** | **float** |  | 
**wind_gusts_kmh** | **float** |  | 
**humidity_pct** | **float** |  | 
**cloud_cover_pct** | **float** |  | 
**sunshine_hours** | **float** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**cm2_micros** | **int** |  | 
**organic_clicks** | **int** | Search Console clicks that day; null where the shop does not measure them. | [optional] 
**paid_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 
**paid_impressions** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_weather_day import AmICitedEshopWeatherDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopWeatherDay from a JSON string
am_i_cited_eshop_weather_day_instance = AmICitedEshopWeatherDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopWeatherDay.to_json())

# convert the object into a dict
am_i_cited_eshop_weather_day_dict = am_i_cited_eshop_weather_day_instance.to_dict()
# create an instance of AmICitedEshopWeatherDay from a dict
am_i_cited_eshop_weather_day_from_dict = AmICitedEshopWeatherDay.from_dict(am_i_cited_eshop_weather_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


