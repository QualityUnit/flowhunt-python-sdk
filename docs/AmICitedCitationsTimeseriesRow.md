# AmICitedCitationsTimeseriesRow

One bucket on the timeseries chart.  ``citations[label] = count`` for every series rendered on that day. Days with zero for a tracked series still get an entry with ``0`` so the chart draws flat segments cleanly.  ``total`` is that day's count across *every* brand/host, not just the rendered series — the denominator a share must be taken over. Summing the visible series instead makes the top-N cut inflate every share.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**citations** | **Dict[str, int]** |  | 
**total** | **int** |  | [optional] [default to 0]
**positions** | **Dict[str, float]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_citations_timeseries_row import AmICitedCitationsTimeseriesRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCitationsTimeseriesRow from a JSON string
am_i_cited_citations_timeseries_row_instance = AmICitedCitationsTimeseriesRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedCitationsTimeseriesRow.to_json())

# convert the object into a dict
am_i_cited_citations_timeseries_row_dict = am_i_cited_citations_timeseries_row_instance.to_dict()
# create an instance of AmICitedCitationsTimeseriesRow from a dict
am_i_cited_citations_timeseries_row_from_dict = AmICitedCitationsTimeseriesRow.from_dict(am_i_cited_citations_timeseries_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


