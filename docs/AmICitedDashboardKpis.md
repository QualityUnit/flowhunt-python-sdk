# AmICitedDashboardKpis

Collection of headline KPI metrics for the AmICited dashboard.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**visibility** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | 
**share_of_voice** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | 
**avg_position** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | 
**citations** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | 
**tracked_prompts** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | 
**missing_prompts** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | 
**brand_mentions** | [**AmICitedKpiMetric**](AmICitedKpiMetric.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_dashboard_kpis import AmICitedDashboardKpis

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDashboardKpis from a JSON string
am_i_cited_dashboard_kpis_instance = AmICitedDashboardKpis.from_json(json)
# print the JSON string representation of the object
print(AmICitedDashboardKpis.to_json())

# convert the object into a dict
am_i_cited_dashboard_kpis_dict = am_i_cited_dashboard_kpis_instance.to_dict()
# create an instance of AmICitedDashboardKpis from a dict
am_i_cited_dashboard_kpis_from_dict = AmICitedDashboardKpis.from_dict(am_i_cited_dashboard_kpis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


