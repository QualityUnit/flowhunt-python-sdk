# AnnotationCheckpointResponse

A scheduled checkpoint with its latest live evaluation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkpoint_id** | **str** |  | 
**expectation_id** | **str** |  | 
**horizon_days** | **int** |  | [optional] 
**evaluate_on** | **date** |  | 
**status** | [**CheckpointStatus**](CheckpointStatus.md) |  | 
**final_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | [optional] 
**resolved_by_user_id** | **str** |  | [optional] 
**resolved_reason** | **str** |  | [optional] 
**resolved_at** | **datetime** |  | [optional] 
**resolved_evaluation_id** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**latest_evaluation** | [**AnnotationEvaluationResponse**](AnnotationEvaluationResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_checkpoint_response import AnnotationCheckpointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationCheckpointResponse from a JSON string
annotation_checkpoint_response_instance = AnnotationCheckpointResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationCheckpointResponse.to_json())

# convert the object into a dict
annotation_checkpoint_response_dict = annotation_checkpoint_response_instance.to_dict()
# create an instance of AnnotationCheckpointResponse from a dict
annotation_checkpoint_response_from_dict = AnnotationCheckpointResponse.from_dict(annotation_checkpoint_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


