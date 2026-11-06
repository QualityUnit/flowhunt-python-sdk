# AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries

What one source reported, day by day, under the platform's own name.  One series per figure, because the report directory draws a card per report a source serves: six cards showing that source's keyword count would say nothing about which of them answers which question.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**keywords** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**clicks** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**impressions** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**campaigns** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Empty for an organic source, which has no campaigns — a different statement from having none running. | 
**pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**directories** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) | Empty for a paid source: a directory is derived on the organic write path and no paid row carries one. | 

## Example

```python
from flowhunt.models.app_presentation_schemas_responses_amicited_traffic_series_am_i_cited_traffic_source_series import AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries from a JSON string
app_presentation_schemas_responses_amicited_traffic_series_am_i_cited_traffic_source_series_instance = AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.from_json(json)
# print the JSON string representation of the object
print(AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.to_json())

# convert the object into a dict
app_presentation_schemas_responses_amicited_traffic_series_am_i_cited_traffic_source_series_dict = app_presentation_schemas_responses_amicited_traffic_series_am_i_cited_traffic_source_series_instance.to_dict()
# create an instance of AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries from a dict
app_presentation_schemas_responses_amicited_traffic_series_am_i_cited_traffic_source_series_from_dict = AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.from_dict(app_presentation_schemas_responses_amicited_traffic_series_am_i_cited_traffic_source_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


