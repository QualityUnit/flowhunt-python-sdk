# AnnotationEvaluationResponse

The latest live automatic evaluation for a checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**evaluation_id** | **str** |  | 
**method_version** | **int** |  | 
**baseline_start** | **date** |  | 
**baseline_end** | **date** |  | 
**post_start** | **date** |  | 
**post_end** | **date** |  | 
**baseline_value** | **str** |  | [optional] 
**post_value** | **str** |  | [optional] 
**delta_absolute** | **str** |  | [optional] 
**delta_percent** | **str** |  | [optional] 
**reference_delta_percent** | **str** |  | [optional] 
**net_delta_percent** | **str** |  | [optional] 
**automatic_verdict** | [**FinalVerdict**](FinalVerdict.md) |  | 
**inconclusive_reason** | [**InconclusiveReason**](InconclusiveReason.md) |  | [optional] 
**sample_size** | **int** |  | [optional] 
**currency_code** | **str** |  | [optional] 
**superseded_by_evaluation_id** | **str** |  | [optional] 
**evaluated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.annotation_evaluation_response import AnnotationEvaluationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationEvaluationResponse from a JSON string
annotation_evaluation_response_instance = AnnotationEvaluationResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationEvaluationResponse.to_json())

# convert the object into a dict
annotation_evaluation_response_dict = annotation_evaluation_response_instance.to_dict()
# create an instance of AnnotationEvaluationResponse from a dict
annotation_evaluation_response_from_dict = AnnotationEvaluationResponse.from_dict(annotation_evaluation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


