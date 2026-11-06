# AnnotationReportRollupBucketResponse

Represent one dimension bucket and its locally correct denominator.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**met** | **int** |  | 
**missed** | **int** |  | 
**inconclusive** | **int** |  | 
**due** | **int** |  | 
**pending** | **int** |  | 
**manually_overridden** | **int** |  | 
**key** | **str** |  | 
**label** | **str** |  | 
**resolved_denominator** | **int** |  | 
**success_rate** | **float** |  | 

## Example

```python
from flowhunt.models.annotation_report_rollup_bucket_response import AnnotationReportRollupBucketResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationReportRollupBucketResponse from a JSON string
annotation_report_rollup_bucket_response_instance = AnnotationReportRollupBucketResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationReportRollupBucketResponse.to_json())

# convert the object into a dict
annotation_report_rollup_bucket_response_dict = annotation_report_rollup_bucket_response_instance.to_dict()
# create an instance of AnnotationReportRollupBucketResponse from a dict
annotation_report_rollup_bucket_response_from_dict = AnnotationReportRollupBucketResponse.from_dict(annotation_report_rollup_bucket_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


