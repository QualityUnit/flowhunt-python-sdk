# AmICitedEshopWeatherPlace

One market the weather is read over, and what it is worth here.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**city** | **str** |  | 
**country** | **str** |  | 
**latitude** | **float** | The archive grid cell&#39;s centre, not the town&#39;s own point. | 
**longitude** | **float** |  | 
**revenue_share** | **float** | This market&#39;s share of the revenue the places cover between them, 0 to 1. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_weather_place import AmICitedEshopWeatherPlace

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopWeatherPlace from a JSON string
am_i_cited_eshop_weather_place_instance = AmICitedEshopWeatherPlace.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopWeatherPlace.to_json())

# convert the object into a dict
am_i_cited_eshop_weather_place_dict = am_i_cited_eshop_weather_place_instance.to_dict()
# create an instance of AmICitedEshopWeatherPlace from a dict
am_i_cited_eshop_weather_place_from_dict = AmICitedEshopWeatherPlace.from_dict(am_i_cited_eshop_weather_place_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


