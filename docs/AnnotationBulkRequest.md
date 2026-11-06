# AnnotationBulkRequest

Apply one mutation to a bounded annotation selection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**AnnotationBulkAction**](AnnotationBulkAction.md) |  | 
**annotation_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.annotation_bulk_request import AnnotationBulkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationBulkRequest from a JSON string
annotation_bulk_request_instance = AnnotationBulkRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationBulkRequest.to_json())

# convert the object into a dict
annotation_bulk_request_dict = annotation_bulk_request_instance.to_dict()
# create an instance of AnnotationBulkRequest from a dict
annotation_bulk_request_from_dict = AnnotationBulkRequest.from_dict(annotation_bulk_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


