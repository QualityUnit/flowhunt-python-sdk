# AnnotationReportRollupsResponse

Represent all buckets for one requested report dimension.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **str** |  | 
**buckets** | [**List[AnnotationReportRollupBucketResponse]**](AnnotationReportRollupBucketResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_report_rollups_response import AnnotationReportRollupsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationReportRollupsResponse from a JSON string
annotation_report_rollups_response_instance = AnnotationReportRollupsResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationReportRollupsResponse.to_json())

# convert the object into a dict
annotation_report_rollups_response_dict = annotation_report_rollups_response_instance.to_dict()
# create an instance of AnnotationReportRollupsResponse from a dict
annotation_report_rollups_response_from_dict = AnnotationReportRollupsResponse.from_dict(annotation_report_rollups_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


