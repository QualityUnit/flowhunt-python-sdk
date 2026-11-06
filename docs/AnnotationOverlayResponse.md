# AnnotationOverlayResponse

Chart overlay payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotations** | [**List[AnnotationOverlayItemResponse]**](AnnotationOverlayItemResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_overlay_response import AnnotationOverlayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationOverlayResponse from a JSON string
annotation_overlay_response_instance = AnnotationOverlayResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationOverlayResponse.to_json())

# convert the object into a dict
annotation_overlay_response_dict = annotation_overlay_response_instance.to_dict()
# create an instance of AnnotationOverlayResponse from a dict
annotation_overlay_response_from_dict = AnnotationOverlayResponse.from_dict(annotation_overlay_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


