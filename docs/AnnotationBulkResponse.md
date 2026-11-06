# AnnotationBulkResponse

Affected count and explicit partial failures for a bulk mutation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affected_count** | **int** |  | 
**skipped_count** | **int** |  | 
**skipped** | [**List[AnnotationBulkSkippedResponse]**](AnnotationBulkSkippedResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_bulk_response import AnnotationBulkResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationBulkResponse from a JSON string
annotation_bulk_response_instance = AnnotationBulkResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationBulkResponse.to_json())

# convert the object into a dict
annotation_bulk_response_dict = annotation_bulk_response_instance.to_dict()
# create an instance of AnnotationBulkResponse from a dict
annotation_bulk_response_from_dict = AnnotationBulkResponse.from_dict(annotation_bulk_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


