# AmICitedMetricsTimeseriesRow

One day's per-series citation counts on the metrics timeseries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**citations** | **Dict[str, int]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_metrics_timeseries_row import AmICitedMetricsTimeseriesRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetricsTimeseriesRow from a JSON string
am_i_cited_metrics_timeseries_row_instance = AmICitedMetricsTimeseriesRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetricsTimeseriesRow.to_json())

# convert the object into a dict
am_i_cited_metrics_timeseries_row_dict = am_i_cited_metrics_timeseries_row_instance.to_dict()
# create an instance of AmICitedMetricsTimeseriesRow from a dict
am_i_cited_metrics_timeseries_row_from_dict = AmICitedMetricsTimeseriesRow.from_dict(am_i_cited_metrics_timeseries_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


