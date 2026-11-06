# MmmModelCreateRequest

Represent MmmModelCreateRequest values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**purpose** | [**MmmPurpose**](MmmPurpose.md) | Inferred from outcome when omitted. | [optional] 
**outcome** | [**MmmOutcome**](MmmOutcome.md) |  | 
**currency** | **str** |  | 
**history_start** | **date** |  | 
**history_end** | **date** |  | 
**channel_mapping** | [**List[MmmChannelMapping]**](MmmChannelMapping.md) |  | 
**experimental** | **bool** |  | [optional] [default to False]
**organic_channel_keys** | **List[str]** |  | [optional] 
**goal** | [**MmmConversionGoal**](MmmConversionGoal.md) |  | [optional] 

## Example

```python
from flowhunt.models.mmm_model_create_request import MmmModelCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelCreateRequest from a JSON string
mmm_model_create_request_instance = MmmModelCreateRequest.from_json(json)
# print the JSON string representation of the object
print(MmmModelCreateRequest.to_json())

# convert the object into a dict
mmm_model_create_request_dict = mmm_model_create_request_instance.to_dict()
# create an instance of MmmModelCreateRequest from a dict
mmm_model_create_request_from_dict = MmmModelCreateRequest.from_dict(mmm_model_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


