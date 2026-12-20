# AmICitedTrafficScopeSeries

The page figures of one URL asked for in `scope_values`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope_value** | **str** |  | 
**pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**directories** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**click_pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**clicks** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**impressions** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**paid_pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**paid_click_pages** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 
**paid_clicks** | [**List[AmICitedTrafficSeriesPoint]**](AmICitedTrafficSeriesPoint.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_traffic_scope_series import AmICitedTrafficScopeSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTrafficScopeSeries from a JSON string
am_i_cited_traffic_scope_series_instance = AmICitedTrafficScopeSeries.from_json(json)
# print the JSON string representation of the object
print(AmICitedTrafficScopeSeries.to_json())

# convert the object into a dict
am_i_cited_traffic_scope_series_dict = am_i_cited_traffic_scope_series_instance.to_dict()
# create an instance of AmICitedTrafficScopeSeries from a dict
am_i_cited_traffic_scope_series_from_dict = AmICitedTrafficScopeSeries.from_dict(am_i_cited_traffic_scope_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


