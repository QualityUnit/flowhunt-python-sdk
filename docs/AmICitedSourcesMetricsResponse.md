# AmICitedSourcesMetricsResponse

Response payload for the AmICited sources metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**brand_name** | **str** |  | [optional] 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**stats** | [**AmICitedSourcesStats**](AmICitedSourcesStats.md) |  | 
**providers** | [**List[AmICitedSeriesMeta]**](AmICitedSeriesMeta.md) |  | 
**dates** | **List[date]** |  | 
**provider_series** | [**List[AmICitedSourceProviderSeries]**](AmICitedSourceProviderSeries.md) |  | 
**domain_series** | [**List[AmICitedSourceDomainSeries]**](AmICitedSourceDomainSeries.md) |  | 
**url_series** | [**List[AmICitedSourceUrlSeries]**](AmICitedSourceUrlSeries.md) |  | 
**domains** | [**List[AmICitedSourceDomainRow]**](AmICitedSourceDomainRow.md) |  | 
**urls** | [**List[AmICitedSourceUrlRow]**](AmICitedSourceUrlRow.md) |  | 
**mix** | **Dict[str, Dict[str, List[int]]]** |  | [optional] 
**weekly_cadence** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_sources_metrics_response import AmICitedSourcesMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourcesMetricsResponse from a JSON string
am_i_cited_sources_metrics_response_instance = AmICitedSourcesMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourcesMetricsResponse.to_json())

# convert the object into a dict
am_i_cited_sources_metrics_response_dict = am_i_cited_sources_metrics_response_instance.to_dict()
# create an instance of AmICitedSourcesMetricsResponse from a dict
am_i_cited_sources_metrics_response_from_dict = AmICitedSourcesMetricsResponse.from_dict(am_i_cited_sources_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


