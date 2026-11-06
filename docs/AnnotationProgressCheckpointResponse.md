# AnnotationProgressCheckpointResponse

One checkpoint on an expectation's timeline, measured or not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkpoint_id** | **str** |  | 
**evaluate_on** | **date** |  | 
**horizon_days** | **int** |  | [optional] 
**status** | [**CheckpointStatus**](CheckpointStatus.md) |  | 
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [optional] 
**is_measured_here** | **bool** |  | 

## Example

```python
from flowhunt.models.annotation_progress_checkpoint_response import AnnotationProgressCheckpointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationProgressCheckpointResponse from a JSON string
annotation_progress_checkpoint_response_instance = AnnotationProgressCheckpointResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationProgressCheckpointResponse.to_json())

# convert the object into a dict
annotation_progress_checkpoint_response_dict = annotation_progress_checkpoint_response_instance.to_dict()
# create an instance of AnnotationProgressCheckpointResponse from a dict
annotation_progress_checkpoint_response_from_dict = AnnotationProgressCheckpointResponse.from_dict(annotation_progress_checkpoint_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


