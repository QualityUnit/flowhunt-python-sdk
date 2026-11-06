# AnnotationProgressRowResponse

Pace, evidence, and optional projection for one future checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **str** |  | 
**checkpoint_id** | **str** |  | 
**metric_key** | **str** |  | 
**metric_label** | **str** |  | 
**unit** | [**AppDomainAmicitedAnnotationsEnumsMetricUnit**](AppDomainAmicitedAnnotationsEnumsMetricUnit.md) |  | 
**channel** | [**AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  | 
**operator** | [**ExpectationOperator**](ExpectationOperator.md) |  | 
**target_type** | [**ExpectationTargetType**](ExpectationTargetType.md) |  | 
**target_value** | **str** |  | 
**condition** | **str** |  | 
**event_date** | **date** |  | 
**evaluate_on** | **date** |  | 
**days_elapsed** | **int** |  | 
**days_total** | **int** |  | 
**days_remaining** | **int** |  | 
**data_complete_to** | **date** |  | 
**baseline_start** | **date** |  | 
**baseline_end** | **date** |  | 
**series_start** | **date** |  | 
**checkpoints** | [**List[AnnotationProgressCheckpointResponse]**](AnnotationProgressCheckpointResponse.md) |  | 
**baseline_value** | **str** |  | [optional] 
**current_value** | **str** |  | [optional] 
**current_delta_absolute** | **str** |  | [optional] 
**current_delta_percent** | **str** |  | [optional] 
**reference_delta_percent** | **str** |  | [optional] 
**net_delta_percent** | **str** |  | [optional] 
**required_delta_percent** | **str** |  | [optional] 
**pace_ratio** | **str** |  | [optional] 
**target_value_absolute** | **str** |  | [optional] 
**projection** | [**AnnotationProgressProjectionResponse**](AnnotationProgressProjectionResponse.md) |  | [optional] 
**projection_unavailable_reason** | **str** |  | [optional] 
**daily_series** | [**List[AnnotationProgressDailyPointResponse]**](AnnotationProgressDailyPointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_progress_row_response import AnnotationProgressRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationProgressRowResponse from a JSON string
annotation_progress_row_response_instance = AnnotationProgressRowResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationProgressRowResponse.to_json())

# convert the object into a dict
annotation_progress_row_response_dict = annotation_progress_row_response_instance.to_dict()
# create an instance of AnnotationProgressRowResponse from a dict
annotation_progress_row_response_from_dict = AnnotationProgressRowResponse.from_dict(annotation_progress_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


