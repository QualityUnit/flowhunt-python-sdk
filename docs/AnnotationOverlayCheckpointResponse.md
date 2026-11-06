# AnnotationOverlayCheckpointResponse

One ordered checkpoint needed to draw the annotation timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**evaluate_on** | **date** |  | 
**status** | [**CheckpointStatus**](CheckpointStatus.md) |  | 
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_overlay_checkpoint_response import AnnotationOverlayCheckpointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationOverlayCheckpointResponse from a JSON string
annotation_overlay_checkpoint_response_instance = AnnotationOverlayCheckpointResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationOverlayCheckpointResponse.to_json())

# convert the object into a dict
annotation_overlay_checkpoint_response_dict = annotation_overlay_checkpoint_response_instance.to_dict()
# create an instance of AnnotationOverlayCheckpointResponse from a dict
annotation_overlay_checkpoint_response_from_dict = AnnotationOverlayCheckpointResponse.from_dict(annotation_overlay_checkpoint_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


