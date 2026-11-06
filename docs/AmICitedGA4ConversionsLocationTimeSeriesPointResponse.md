# AmICitedGA4ConversionsLocationTimeSeriesPointResponse

One reporting-currency-resolved conversion location day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 
**unpriced_value_currencies** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_conversions_location_time_series_point_response import AmICitedGA4ConversionsLocationTimeSeriesPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4ConversionsLocationTimeSeriesPointResponse from a JSON string
am_i_cited_ga4_conversions_location_time_series_point_response_instance = AmICitedGA4ConversionsLocationTimeSeriesPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4ConversionsLocationTimeSeriesPointResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_conversions_location_time_series_point_response_dict = am_i_cited_ga4_conversions_location_time_series_point_response_instance.to_dict()
# create an instance of AmICitedGA4ConversionsLocationTimeSeriesPointResponse from a dict
am_i_cited_ga4_conversions_location_time_series_point_response_from_dict = AmICitedGA4ConversionsLocationTimeSeriesPointResponse.from_dict(am_i_cited_ga4_conversions_location_time_series_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


