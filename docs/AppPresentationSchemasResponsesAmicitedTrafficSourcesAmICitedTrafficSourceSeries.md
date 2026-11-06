# AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries

What one source sent over the window, day by day and in total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**clicks** | [**List[AmICitedTrafficSourcePoint]**](AmICitedTrafficSourcePoint.md) |  | 
**impressions** | [**List[AmICitedTrafficSourcePoint]**](AmICitedTrafficSourcePoint.md) |  | 
**total_clicks** | **int** |  | 
**total_impressions** | **int** |  | 
**average_position** | **float** | Impression-weighted rank, for a source that ranks. Null for an ad platform, for Discover and Google News, which Search Console reports with no position at all, and for Bing, whose site totals carry no position. | [optional] 
**cost_micros** | **int** | What the window cost, for a source that charges. Null for an organic surface, and for an ad platform billed in more than one currency this window, where one figure would be in neither. | [optional] 
**currency_code** | **str** |  | [optional] 
**conversions** | **float** | The ad platform&#39;s own tracked conversions. Currency-free, so a mixed-currency window still reports them. | [optional] 
**prior_clicks** | **int** | The same figure over the comparison window, or null when none was asked for. A source absent from one window reads as zero there rather than as a missing row. | [optional] 
**prior_impressions** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.app_presentation_schemas_responses_amicited_traffic_sources_am_i_cited_traffic_source_series import AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries from a JSON string
app_presentation_schemas_responses_amicited_traffic_sources_am_i_cited_traffic_source_series_instance = AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.from_json(json)
# print the JSON string representation of the object
print(AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.to_json())

# convert the object into a dict
app_presentation_schemas_responses_amicited_traffic_sources_am_i_cited_traffic_source_series_dict = app_presentation_schemas_responses_amicited_traffic_sources_am_i_cited_traffic_source_series_instance.to_dict()
# create an instance of AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries from a dict
app_presentation_schemas_responses_amicited_traffic_sources_am_i_cited_traffic_source_series_from_dict = AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.from_dict(app_presentation_schemas_responses_amicited_traffic_sources_am_i_cited_traffic_source_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


