# AmICitedKpiMetric

A single dashboard KPI with its prior-period value for delta display.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** |  | [optional] 
**prev** | **float** |  | [optional] 
**unit** | **str** |  | [optional] [default to '']

## Example

```python
from flowhunt.models.am_i_cited_kpi_metric import AmICitedKpiMetric

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedKpiMetric from a JSON string
am_i_cited_kpi_metric_instance = AmICitedKpiMetric.from_json(json)
# print the JSON string representation of the object
print(AmICitedKpiMetric.to_json())

# convert the object into a dict
am_i_cited_kpi_metric_dict = am_i_cited_kpi_metric_instance.to_dict()
# create an instance of AmICitedKpiMetric from a dict
am_i_cited_kpi_metric_from_dict = AmICitedKpiMetric.from_dict(am_i_cited_kpi_metric_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


