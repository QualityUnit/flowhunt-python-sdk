# AnnotationProgressProjectionResponse

Traceable least-squares projection for one future checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** |  | 
**projected_delta_percent** | **str** |  | 
**confidence_low** | **str** |  | 
**confidence_high** | **str** |  | 
**probability_meets_target** | **str** |  | 
**sample_days** | **int** |  | 

## Example

```python
from flowhunt.models.annotation_progress_projection_response import AnnotationProgressProjectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationProgressProjectionResponse from a JSON string
annotation_progress_projection_response_instance = AnnotationProgressProjectionResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationProgressProjectionResponse.to_json())

# convert the object into a dict
annotation_progress_projection_response_dict = annotation_progress_projection_response_instance.to_dict()
# create an instance of AnnotationProgressProjectionResponse from a dict
annotation_progress_projection_response_from_dict = AnnotationProgressProjectionResponse.from_dict(annotation_progress_projection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


