# AmICitedMetricsTimeseries

Series metadata plus per-day rows for the metrics timeseries chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**series** | [**List[AmICitedSeriesMeta]**](AmICitedSeriesMeta.md) |  | 
**rows** | [**List[AmICitedMetricsTimeseriesRow]**](AmICitedMetricsTimeseriesRow.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_metrics_timeseries import AmICitedMetricsTimeseries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetricsTimeseries from a JSON string
am_i_cited_metrics_timeseries_instance = AmICitedMetricsTimeseries.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetricsTimeseries.to_json())

# convert the object into a dict
am_i_cited_metrics_timeseries_dict = am_i_cited_metrics_timeseries_instance.to_dict()
# create an instance of AmICitedMetricsTimeseries from a dict
am_i_cited_metrics_timeseries_from_dict = AmICitedMetricsTimeseries.from_dict(am_i_cited_metrics_timeseries_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


