# AnnotationReportDailyPointResponse

Represent one evaluator-persisted daily metric observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**value** | [**Value3**](Value3.md) |  | 
**reference_value** | [**ReferenceValue**](ReferenceValue.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_report_daily_point_response import AnnotationReportDailyPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationReportDailyPointResponse from a JSON string
annotation_report_daily_point_response_instance = AnnotationReportDailyPointResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationReportDailyPointResponse.to_json())

# convert the object into a dict
annotation_report_daily_point_response_dict = annotation_report_daily_point_response_instance.to_dict()
# create an instance of AnnotationReportDailyPointResponse from a dict
annotation_report_daily_point_response_from_dict = AnnotationReportDailyPointResponse.from_dict(annotation_report_daily_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


