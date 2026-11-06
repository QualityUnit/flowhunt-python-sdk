# AnnotationSparklinesResponse

Compact measured trends for the requested annotation page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AnnotationSparklineItemResponse]**](AnnotationSparklineItemResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_sparklines_response import AnnotationSparklinesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationSparklinesResponse from a JSON string
annotation_sparklines_response_instance = AnnotationSparklinesResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationSparklinesResponse.to_json())

# convert the object into a dict
annotation_sparklines_response_dict = annotation_sparklines_response_instance.to_dict()
# create an instance of AnnotationSparklinesResponse from a dict
annotation_sparklines_response_from_dict = AnnotationSparklinesResponse.from_dict(annotation_sparklines_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


