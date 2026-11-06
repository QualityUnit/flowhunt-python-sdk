# MmmModelUpdateRequest

Represent MmmModelUpdateRequest values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paused** | **bool** |  | [optional] 
**name** | **str** |  | [optional] 
**outcome** | [**MmmOutcome**](MmmOutcome.md) |  | [optional] 
**currency** | **str** |  | [optional] 
**history_start** | **date** |  | [optional] 
**history_end** | **date** |  | [optional] 
**channel_mapping** | [**List[MmmChannelMapping]**](MmmChannelMapping.md) |  | [optional] 
**experimental** | **bool** |  | [optional] 
**organic_channel_keys** | **List[str]** |  | [optional] 
**goal** | [**MmmConversionGoal**](MmmConversionGoal.md) |  | [optional] 

## Example

```python
from flowhunt.models.mmm_model_update_request import MmmModelUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelUpdateRequest from a JSON string
mmm_model_update_request_instance = MmmModelUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(MmmModelUpdateRequest.to_json())

# convert the object into a dict
mmm_model_update_request_dict = mmm_model_update_request_instance.to_dict()
# create an instance of MmmModelUpdateRequest from a dict
mmm_model_update_request_from_dict = MmmModelUpdateRequest.from_dict(mmm_model_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


