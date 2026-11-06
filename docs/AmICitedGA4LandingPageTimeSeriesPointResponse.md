# AmICitedGA4LandingPageTimeSeriesPointResponse

One reporting-currency-resolved daily landing-page observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**organic_traffic** | **int** |  | 
**impressions_organic** | **int** |  | 
**paid_traffic** | **int** |  | 
**impressions_paid** | **int** |  | 
**costs_micros** | **int** |  | 
**attributed_value_micros** | **int** |  | 
**conversion_rate** | **float** |  | 
**value_per_visit_micros** | **float** |  | 
**unpriced_cost_currencies** | **List[str]** |  | 
**unpriced_value_currencies** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_landing_page_time_series_point_response import AmICitedGA4LandingPageTimeSeriesPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4LandingPageTimeSeriesPointResponse from a JSON string
am_i_cited_ga4_landing_page_time_series_point_response_instance = AmICitedGA4LandingPageTimeSeriesPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4LandingPageTimeSeriesPointResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_landing_page_time_series_point_response_dict = am_i_cited_ga4_landing_page_time_series_point_response_instance.to_dict()
# create an instance of AmICitedGA4LandingPageTimeSeriesPointResponse from a dict
am_i_cited_ga4_landing_page_time_series_point_response_from_dict = AmICitedGA4LandingPageTimeSeriesPointResponse.from_dict(am_i_cited_ga4_landing_page_time_series_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


