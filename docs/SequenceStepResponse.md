# SequenceStepResponse

One sign-up sequence email as stored.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step_id** | **str** |  | 
**day_offset** | **int** |  | 
**title** | **str** |  | 
**product** | **str** |  | 
**blocks** | **List[Dict[str, object]]** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.sequence_step_response import SequenceStepResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SequenceStepResponse from a JSON string
sequence_step_response_instance = SequenceStepResponse.from_json(json)
# print the JSON string representation of the object
print(SequenceStepResponse.to_json())

# convert the object into a dict
sequence_step_response_dict = sequence_step_response_instance.to_dict()
# create an instance of SequenceStepResponse from a dict
sequence_step_response_from_dict = SequenceStepResponse.from_dict(sequence_step_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


