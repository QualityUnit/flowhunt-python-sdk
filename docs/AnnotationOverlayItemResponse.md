# AnnotationOverlayItemResponse

Thin chart overlay item; intentionally excludes nested history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**event_date** | **date** |  | 
**title** | **str** |  | 
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | 
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | 
**scope_label** | **str** |  | 
**created_by_name** | **str** |  | [optional] 
**outcome** | [**AnnotationOutcome**](AnnotationOutcome.md) |  | 
**net_delta_percent** | **str** |  | [optional] 
**next_evaluate_on** | **date** |  | [optional] 
**checkpoint_count** | **int** |  | 
**checkpoints** | [**List[AnnotationOverlayCheckpointResponse]**](AnnotationOverlayCheckpointResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_overlay_item_response import AnnotationOverlayItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationOverlayItemResponse from a JSON string
annotation_overlay_item_response_instance = AnnotationOverlayItemResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationOverlayItemResponse.to_json())

# convert the object into a dict
annotation_overlay_item_response_dict = annotation_overlay_item_response_instance.to_dict()
# create an instance of AnnotationOverlayItemResponse from a dict
annotation_overlay_item_response_from_dict = AnnotationOverlayItemResponse.from_dict(annotation_overlay_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


