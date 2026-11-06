# AnnotationReportSummaryResponse

Represent global outcome counts and the server-owned success explanation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**met** | **int** |  | 
**missed** | **int** |  | 
**inconclusive** | **int** |  | 
**due** | **int** |  | 
**pending** | **int** |  | 
**manually_overridden** | **int** |  | 
**annotations_in_range** | **int** |  | 
**annotations_without_expectations** | **int** |  | 
**next_evaluate_on** | **date** |  | 
**resolved_denominator** | **int** |  | 
**success_rate** | **float** |  | 
**calculation_note** | **str** |  | 

## Example

```python
from flowhunt.models.annotation_report_summary_response import AnnotationReportSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationReportSummaryResponse from a JSON string
annotation_report_summary_response_instance = AnnotationReportSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationReportSummaryResponse.to_json())

# convert the object into a dict
annotation_report_summary_response_dict = annotation_report_summary_response_instance.to_dict()
# create an instance of AnnotationReportSummaryResponse from a dict
annotation_report_summary_response_from_dict = AnnotationReportSummaryResponse.from_dict(annotation_report_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


