# AmICitedEshopWeatherUplift

One weather bucket, against the same weekdays' average.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | [**WeatherBucket**](WeatherBucket.md) |  | 
**days** | **int** | Trading days in this bucket. A thin bucket is reported, not hidden. | 
**revenue_uplift_micros** | **float** | Mean difference from the same weekday&#39;s average revenue. | 
**contribution_uplift_micros** | **float** |  | 
**orders_uplift** | **float** |  | 
**mean_revenue_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_weather_uplift import AmICitedEshopWeatherUplift

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopWeatherUplift from a JSON string
am_i_cited_eshop_weather_uplift_instance = AmICitedEshopWeatherUplift.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopWeatherUplift.to_json())

# convert the object into a dict
am_i_cited_eshop_weather_uplift_dict = am_i_cited_eshop_weather_uplift_instance.to_dict()
# create an instance of AmICitedEshopWeatherUplift from a dict
am_i_cited_eshop_weather_uplift_from_dict = AmICitedEshopWeatherUplift.from_dict(am_i_cited_eshop_weather_uplift_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


