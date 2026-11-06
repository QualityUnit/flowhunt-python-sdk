# AnnotationResolveRequest

Manual checkpoint verdict and its explanation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | 
**reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.annotation_resolve_request import AnnotationResolveRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationResolveRequest from a JSON string
annotation_resolve_request_instance = AnnotationResolveRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationResolveRequest.to_json())

# convert the object into a dict
annotation_resolve_request_dict = annotation_resolve_request_instance.to_dict()
# create an instance of AnnotationResolveRequest from a dict
annotation_resolve_request_from_dict = AnnotationResolveRequest.from_dict(annotation_resolve_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


