# GSCMetricChangesResponse

Current-versus-comparison metric changes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 

## Example

```python
from flowhunt.models.gsc_metric_changes_response import GSCMetricChangesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCMetricChangesResponse from a JSON string
gsc_metric_changes_response_instance = GSCMetricChangesResponse.from_json(json)
# print the JSON string representation of the object
print(GSCMetricChangesResponse.to_json())

# convert the object into a dict
gsc_metric_changes_response_dict = gsc_metric_changes_response_instance.to_dict()
# create an instance of GSCMetricChangesResponse from a dict
gsc_metric_changes_response_from_dict = GSCMetricChangesResponse.from_dict(gsc_metric_changes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


