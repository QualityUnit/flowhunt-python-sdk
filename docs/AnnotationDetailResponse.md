# AnnotationDetailResponse

Full annotation detail with expectations and evaluations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**title** | **str** |  | 
**note** | **str** |  | 
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | 
**source_key** | **str** |  | [optional] 
**event_at** | **datetime** |  | 
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | 
**scope_value** | **str** |  | 
**production_cost_micros** | **int** |  | [optional] 
**cost_currency_code** | **str** |  | [optional] 
**created_by_user_id** | **str** |  | [optional] 
**created_by_name** | **str** |  | [optional] 
**closed_at** | **datetime** |  | [optional] 
**closed_verdict** | [**AnnotationClosureVerdict**](AnnotationClosureVerdict.md) |  | [optional] 
**closed_reason** | **str** |  | [optional] 
**closed_by_name** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**deleted_at** | **datetime** |  | [optional] 
**expectations** | [**List[AnnotationExpectationResponse]**](AnnotationExpectationResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_detail_response import AnnotationDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationDetailResponse from a JSON string
annotation_detail_response_instance = AnnotationDetailResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationDetailResponse.to_json())

# convert the object into a dict
annotation_detail_response_dict = annotation_detail_response_instance.to_dict()
# create an instance of AnnotationDetailResponse from a dict
annotation_detail_response_from_dict = AnnotationDetailResponse.from_dict(annotation_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


