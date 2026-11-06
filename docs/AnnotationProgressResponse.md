# AnnotationProgressResponse

All in-flight timelines for one annotation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AnnotationProgressRowResponse]**](AnnotationProgressRowResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_progress_response import AnnotationProgressResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationProgressResponse from a JSON string
annotation_progress_response_instance = AnnotationProgressResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationProgressResponse.to_json())

# convert the object into a dict
annotation_progress_response_dict = annotation_progress_response_instance.to_dict()
# create an instance of AnnotationProgressResponse from a dict
annotation_progress_response_from_dict = AnnotationProgressResponse.from_dict(annotation_progress_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


