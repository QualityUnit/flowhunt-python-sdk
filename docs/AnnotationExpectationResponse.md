# AnnotationExpectationResponse

A persisted expectation and all of its checkpoints.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **str** |  | 
**metric_key** | **str** |  | 
**channel** | [**AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  | 
**operator** | [**ExpectationOperator**](ExpectationOperator.md) |  | 
**target_type** | [**ExpectationTargetType**](ExpectationTargetType.md) |  | 
**target_value** | **str** |  | 
**currency_code** | **str** |  | [optional] 
**dimensions** | **Dict[str, object]** |  | [optional] 
**baseline_days** | **int** |  | 
**detrend** | [**DetrendReference**](DetrendReference.md) |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**checkpoints** | [**List[AnnotationCheckpointResponse]**](AnnotationCheckpointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_expectation_response import AnnotationExpectationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationExpectationResponse from a JSON string
annotation_expectation_response_instance = AnnotationExpectationResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationExpectationResponse.to_json())

# convert the object into a dict
annotation_expectation_response_dict = annotation_expectation_response_instance.to_dict()
# create an instance of AnnotationExpectationResponse from a dict
annotation_expectation_response_from_dict = AnnotationExpectationResponse.from_dict(annotation_expectation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


