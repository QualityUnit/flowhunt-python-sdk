# AnnotationCheckpointUpsertRequest

A relative horizon or an explicitly selected evaluation date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkpoint_id** | **str** |  | [optional] 
**horizon_days** | **int** |  | [optional] 
**evaluate_on** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.annotation_checkpoint_upsert_request import AnnotationCheckpointUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationCheckpointUpsertRequest from a JSON string
annotation_checkpoint_upsert_request_instance = AnnotationCheckpointUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationCheckpointUpsertRequest.to_json())

# convert the object into a dict
annotation_checkpoint_upsert_request_dict = annotation_checkpoint_upsert_request_instance.to_dict()
# create an instance of AnnotationCheckpointUpsertRequest from a dict
annotation_checkpoint_upsert_request_from_dict = AnnotationCheckpointUpsertRequest.from_dict(annotation_checkpoint_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


