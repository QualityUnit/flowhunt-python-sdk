# AmICitedMetricsRange

The date window a metrics response was computed over.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | **int** |  | 
**start_date** | **date** |  | 
**end_date** | **date** |  | 

## Example

```python
from flowhunt.models.am_i_cited_metrics_range import AmICitedMetricsRange

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetricsRange from a JSON string
am_i_cited_metrics_range_instance = AmICitedMetricsRange.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetricsRange.to_json())

# convert the object into a dict
am_i_cited_metrics_range_dict = am_i_cited_metrics_range_instance.to_dict()
# create an instance of AmICitedMetricsRange from a dict
am_i_cited_metrics_range_from_dict = AmICitedMetricsRange.from_dict(am_i_cited_metrics_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


