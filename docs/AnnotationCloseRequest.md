# AnnotationCloseRequest

Human judgement used to close a whole annotation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | [**AnnotationClosureVerdict**](AnnotationClosureVerdict.md) |  | 
**reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.annotation_close_request import AnnotationCloseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationCloseRequest from a JSON string
annotation_close_request_instance = AnnotationCloseRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationCloseRequest.to_json())

# convert the object into a dict
annotation_close_request_dict = annotation_close_request_instance.to_dict()
# create an instance of AnnotationCloseRequest from a dict
annotation_close_request_from_dict = AnnotationCloseRequest.from_dict(annotation_close_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


