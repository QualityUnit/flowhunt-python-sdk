# MmmSuggestedCampaignGroupResponse

One proposed campaign group: a channel name and the campaigns in it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**campaign_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.mmm_suggested_campaign_group_response import MmmSuggestedCampaignGroupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmSuggestedCampaignGroupResponse from a JSON string
mmm_suggested_campaign_group_response_instance = MmmSuggestedCampaignGroupResponse.from_json(json)
# print the JSON string representation of the object
print(MmmSuggestedCampaignGroupResponse.to_json())

# convert the object into a dict
mmm_suggested_campaign_group_response_dict = mmm_suggested_campaign_group_response_instance.to_dict()
# create an instance of MmmSuggestedCampaignGroupResponse from a dict
mmm_suggested_campaign_group_response_from_dict = MmmSuggestedCampaignGroupResponse.from_dict(mmm_suggested_campaign_group_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


