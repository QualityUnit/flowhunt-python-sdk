# MmmOrganicChannelKeyResponse

One cleansed GA4 channel label selectable as organic activity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**label** | **str** |  | 

## Example

```python
from flowhunt.models.mmm_organic_channel_key_response import MmmOrganicChannelKeyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmOrganicChannelKeyResponse from a JSON string
mmm_organic_channel_key_response_instance = MmmOrganicChannelKeyResponse.from_json(json)
# print the JSON string representation of the object
print(MmmOrganicChannelKeyResponse.to_json())

# convert the object into a dict
mmm_organic_channel_key_response_dict = mmm_organic_channel_key_response_instance.to_dict()
# create an instance of MmmOrganicChannelKeyResponse from a dict
mmm_organic_channel_key_response_from_dict = MmmOrganicChannelKeyResponse.from_dict(mmm_organic_channel_key_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


