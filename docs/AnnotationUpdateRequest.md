# AnnotationUpdateRequest

Mutable annotation fields; producer identity is deliberately absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**note** | **str** |  | [optional] 
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | [optional] 
**event_at** | **datetime** |  | [optional] 
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | [optional] 
**scope_value** | **str** |  | [optional] 
**production_cost_micros** | **int** |  | [optional] 
**cost_currency_code** | **str** |  | [optional] 
**expectations** | [**List[AnnotationExpectationUpsertRequest]**](AnnotationExpectationUpsertRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_update_request import AnnotationUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationUpdateRequest from a JSON string
annotation_update_request_instance = AnnotationUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationUpdateRequest.to_json())

# convert the object into a dict
annotation_update_request_dict = annotation_update_request_instance.to_dict()
# create an instance of AnnotationUpdateRequest from a dict
annotation_update_request_from_dict = AnnotationUpdateRequest.from_dict(annotation_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


