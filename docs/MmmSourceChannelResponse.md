# MmmSourceChannelResponse

Represent MmmSourceChannelResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_key** | **str** |  | 
**label** | **str** |  | 
**platform** | **str** |  | 
**active** | **bool** |  | 
**source** | [**MmmChannelSource**](MmmChannelSource.md) |  | [optional] 
**activity_unit** | **str** |  | [optional] 
**first_date** | **date** |  | [optional] 
**last_date** | **date** |  | [optional] 
**weeks** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_source_channel_response import MmmSourceChannelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmSourceChannelResponse from a JSON string
mmm_source_channel_response_instance = MmmSourceChannelResponse.from_json(json)
# print the JSON string representation of the object
print(MmmSourceChannelResponse.to_json())

# convert the object into a dict
mmm_source_channel_response_dict = mmm_source_channel_response_instance.to_dict()
# create an instance of MmmSourceChannelResponse from a dict
mmm_source_channel_response_from_dict = MmmSourceChannelResponse.from_dict(mmm_source_channel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


