# MmmCampaignGroupSuggestionResponse

A background campaign-group suggestion; groups arrive on SUCCESS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**status** | [**TaskStatus**](TaskStatus.md) |  | 
**groups** | [**List[MmmSuggestedCampaignGroupResponse]**](MmmSuggestedCampaignGroupResponse.md) |  | [optional] 
**error_message** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_campaign_group_suggestion_response import MmmCampaignGroupSuggestionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmCampaignGroupSuggestionResponse from a JSON string
mmm_campaign_group_suggestion_response_instance = MmmCampaignGroupSuggestionResponse.from_json(json)
# print the JSON string representation of the object
print(MmmCampaignGroupSuggestionResponse.to_json())

# convert the object into a dict
mmm_campaign_group_suggestion_response_dict = mmm_campaign_group_suggestion_response_instance.to_dict()
# create an instance of MmmCampaignGroupSuggestionResponse from a dict
mmm_campaign_group_suggestion_response_from_dict = MmmCampaignGroupSuggestionResponse.from_dict(mmm_campaign_group_suggestion_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


