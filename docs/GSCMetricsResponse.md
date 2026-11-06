# GSCMetricsResponse

Aggregated GSC metrics for one report period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 

## Example

```python
from flowhunt.models.gsc_metrics_response import GSCMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCMetricsResponse from a JSON string
gsc_metrics_response_instance = GSCMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(GSCMetricsResponse.to_json())

# convert the object into a dict
gsc_metrics_response_dict = gsc_metrics_response_instance.to_dict()
# create an instance of GSCMetricsResponse from a dict
gsc_metrics_response_from_dict = GSCMetricsResponse.from_dict(gsc_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


