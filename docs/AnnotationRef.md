# AnnotationRef


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**title** | **str** |  | 
**category** | **str** |  | 
**event_at** | **str** |  | 

## Example

```python
from flowhunt.models.annotation_ref import AnnotationRef

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationRef from a JSON string
annotation_ref_instance = AnnotationRef.from_json(json)
# print the JSON string representation of the object
print(AnnotationRef.to_json())

# convert the object into a dict
annotation_ref_dict = annotation_ref_instance.to_dict()
# create an instance of AnnotationRef from a dict
annotation_ref_from_dict = AnnotationRef.from_dict(annotation_ref_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


