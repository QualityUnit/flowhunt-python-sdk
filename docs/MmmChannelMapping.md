# MmmChannelMapping

Explicitly map observed platform delivery or selected marketing costs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**source** | [**MmmChannelSource**](MmmChannelSource.md) |  | 
**ad_platforms** | **List[str]** |  | [optional] [default to []]
**custom_cost_ids** | **List[str]** |  | [optional] [default to []]
**marketing_channel_ids** | **List[str]** |  | [optional] [default to []]
**campaign_ids** | **List[str]** |  | [optional] [default to []]
**campaign_rule** | [**MmmCampaignNameRule**](MmmCampaignNameRule.md) |  | [optional] 
**delivery_start** | **date** |  | [optional] 
**delivery_end** | **date** |  | [optional] 
**missing_days_are_zero** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.mmm_channel_mapping import MmmChannelMapping

# TODO update the JSON string below
json = "{}"
# create an instance of MmmChannelMapping from a JSON string
mmm_channel_mapping_instance = MmmChannelMapping.from_json(json)
# print the JSON string representation of the object
print(MmmChannelMapping.to_json())

# convert the object into a dict
mmm_channel_mapping_dict = mmm_channel_mapping_instance.to_dict()
# create an instance of MmmChannelMapping from a dict
mmm_channel_mapping_from_dict = MmmChannelMapping.from_dict(mmm_channel_mapping_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


