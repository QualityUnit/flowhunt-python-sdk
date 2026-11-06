# MmmCampaignGroupSuggestionRequest

Ask for campaign groups of one platform over a model window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**strategy** | **str** |  | [optional] [default to 'ai']
**start** | **date** |  | 
**end** | **date** |  | 
**assigned_campaign_ids** | **List[str]** |  | [optional] 
**taken_names** | **List[str]** |  | [optional] 
**max_groups** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_campaign_group_suggestion_request import MmmCampaignGroupSuggestionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MmmCampaignGroupSuggestionRequest from a JSON string
mmm_campaign_group_suggestion_request_instance = MmmCampaignGroupSuggestionRequest.from_json(json)
# print the JSON string representation of the object
print(MmmCampaignGroupSuggestionRequest.to_json())

# convert the object into a dict
mmm_campaign_group_suggestion_request_dict = mmm_campaign_group_suggestion_request_instance.to_dict()
# create an instance of MmmCampaignGroupSuggestionRequest from a dict
mmm_campaign_group_suggestion_request_from_dict = MmmCampaignGroupSuggestionRequest.from_dict(mmm_campaign_group_suggestion_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


