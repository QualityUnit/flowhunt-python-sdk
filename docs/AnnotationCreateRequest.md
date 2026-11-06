# AnnotationCreateRequest

Create a manual annotation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**note** | **str** |  | [optional] [default to '']
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | 
**event_at** | **datetime** |  | 
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | 
**scope_value** | **str** |  | [optional] [default to '']
**production_cost_micros** | **int** |  | [optional] 
**cost_currency_code** | **str** |  | [optional] 
**expectations** | [**List[AnnotationExpectationUpsertRequest]**](AnnotationExpectationUpsertRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_create_request import AnnotationCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationCreateRequest from a JSON string
annotation_create_request_instance = AnnotationCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationCreateRequest.to_json())

# convert the object into a dict
annotation_create_request_dict = annotation_create_request_instance.to_dict()
# create an instance of AnnotationCreateRequest from a dict
annotation_create_request_from_dict = AnnotationCreateRequest.from_dict(annotation_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


