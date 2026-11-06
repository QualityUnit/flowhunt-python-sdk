# SequenceStepRequest

One sign-up sequence email: when it goes out and what it says.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**product** | **str** |  | [optional] [default to 'S']
**blocks** | [**List[CampaignBlock]**](CampaignBlock.md) |  | 
**day_offset** | **int** |  | 

## Example

```python
from flowhunt.models.sequence_step_request import SequenceStepRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SequenceStepRequest from a JSON string
sequence_step_request_instance = SequenceStepRequest.from_json(json)
# print the JSON string representation of the object
print(SequenceStepRequest.to_json())

# convert the object into a dict
sequence_step_request_dict = sequence_step_request_instance.to_dict()
# create an instance of SequenceStepRequest from a dict
sequence_step_request_from_dict = SequenceStepRequest.from_dict(sequence_step_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


