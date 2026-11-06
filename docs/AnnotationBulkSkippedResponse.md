# AnnotationBulkSkippedResponse

One annotation skipped by a bulk mutation and its stable reason.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**reason** | **str** |  | 

## Example

```python
from flowhunt.models.annotation_bulk_skipped_response import AnnotationBulkSkippedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationBulkSkippedResponse from a JSON string
annotation_bulk_skipped_response_instance = AnnotationBulkSkippedResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationBulkSkippedResponse.to_json())

# convert the object into a dict
annotation_bulk_skipped_response_dict = annotation_bulk_skipped_response_instance.to_dict()
# create an instance of AnnotationBulkSkippedResponse from a dict
annotation_bulk_skipped_response_from_dict = AnnotationBulkSkippedResponse.from_dict(annotation_bulk_skipped_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


