# AnnotationExpectationUpsertRequest

A metric expectation and the checkpoints that evaluate it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **str** |  | [optional] 
**metric_key** | **str** |  | 
**channel** | [**MetricChannelInput**](MetricChannelInput.md) |  | 
**operator** | [**ExpectationOperator**](ExpectationOperator.md) |  | 
**target_type** | [**ExpectationTargetType**](ExpectationTargetType.md) |  | 
**target_value** | **int** |  | 
**currency_code** | **str** |  | [optional] 
**dimensions** | **Dict[str, object]** |  | [optional] 
**baseline_days** | **int** |  | 
**detrend** | [**DetrendReference**](DetrendReference.md) |  | [optional] 
**checkpoints** | [**List[AnnotationCheckpointUpsertRequest]**](AnnotationCheckpointUpsertRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.annotation_expectation_upsert_request import AnnotationExpectationUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationExpectationUpsertRequest from a JSON string
annotation_expectation_upsert_request_instance = AnnotationExpectationUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AnnotationExpectationUpsertRequest.to_json())

# convert the object into a dict
annotation_expectation_upsert_request_dict = annotation_expectation_upsert_request_instance.to_dict()
# create an instance of AnnotationExpectationUpsertRequest from a dict
annotation_expectation_upsert_request_from_dict = AnnotationExpectationUpsertRequest.from_dict(annotation_expectation_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


