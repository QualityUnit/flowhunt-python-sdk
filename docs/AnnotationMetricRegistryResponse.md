# AnnotationMetricRegistryResponse

Selectable annotation metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metrics** | [**List[AnnotationMetricResponse]**](AnnotationMetricResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_metric_registry_response import AnnotationMetricRegistryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationMetricRegistryResponse from a JSON string
annotation_metric_registry_response_instance = AnnotationMetricRegistryResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationMetricRegistryResponse.to_json())

# convert the object into a dict
annotation_metric_registry_response_dict = annotation_metric_registry_response_instance.to_dict()
# create an instance of AnnotationMetricRegistryResponse from a dict
annotation_metric_registry_response_from_dict = AnnotationMetricRegistryResponse.from_dict(annotation_metric_registry_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


