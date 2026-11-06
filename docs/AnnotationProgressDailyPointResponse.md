# AnnotationProgressDailyPointResponse

One measured day in an in-flight timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**value** | **str** |  | [optional] 
**reference_value** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.annotation_progress_daily_point_response import AnnotationProgressDailyPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationProgressDailyPointResponse from a JSON string
annotation_progress_daily_point_response_instance = AnnotationProgressDailyPointResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationProgressDailyPointResponse.to_json())

# convert the object into a dict
annotation_progress_daily_point_response_dict = annotation_progress_daily_point_response_instance.to_dict()
# create an instance of AnnotationProgressDailyPointResponse from a dict
annotation_progress_daily_point_response_from_dict = AnnotationProgressDailyPointResponse.from_dict(annotation_progress_daily_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


