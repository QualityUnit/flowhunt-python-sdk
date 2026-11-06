# AnnotationOverviewResponse

Serialize context attached to an observed traffic change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**title** | **str** |  | 
**event_at** | **datetime** |  | 
**category** | **str** |  | 

## Example

```python
from flowhunt.models.annotation_overview_response import AnnotationOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationOverviewResponse from a JSON string
annotation_overview_response_instance = AnnotationOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationOverviewResponse.to_json())

# convert the object into a dict
annotation_overview_response_dict = annotation_overview_response_instance.to_dict()
# create an instance of AnnotationOverviewResponse from a dict
annotation_overview_response_from_dict = AnnotationOverviewResponse.from_dict(annotation_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


