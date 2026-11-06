# AnnotationDeleteRequest

Explicit confirmation required for soft deletion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**confirm** | **bool** |  | 

## Example

```python
from flowhunt.models.annotation_delete_request import AnnotationDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationDeleteRequest from a JSON string
annotation_delete_request_instance = AnnotationDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationDeleteRequest.to_json())

# convert the object into a dict
annotation_delete_request_dict = annotation_delete_request_instance.to_dict()
# create an instance of AnnotationDeleteRequest from a dict
annotation_delete_request_from_dict = AnnotationDeleteRequest.from_dict(annotation_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


