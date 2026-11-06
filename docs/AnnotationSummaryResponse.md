# AnnotationSummaryResponse

Management-list annotation row.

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
**outcome** | [**AnnotationOutcome**](AnnotationOutcome.md) |  | 
**next_evaluate_on** | **date** |  | [optional] 
**checkpoint_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.annotation_summary_response import AnnotationSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationSummaryResponse from a JSON string
annotation_summary_response_instance = AnnotationSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationSummaryResponse.to_json())

# convert the object into a dict
annotation_summary_response_dict = annotation_summary_response_instance.to_dict()
# create an instance of AnnotationSummaryResponse from a dict
annotation_summary_response_from_dict = AnnotationSummaryResponse.from_dict(annotation_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


