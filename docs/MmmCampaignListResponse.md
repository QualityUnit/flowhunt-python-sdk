# MmmCampaignListResponse

A domain's ad campaigns in a window, for splitting platforms into groups.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MmmCampaignResponse]**](MmmCampaignResponse.md) |  | 
**count** | **int** |  | 
**min_active_weeks** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_campaign_list_response import MmmCampaignListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmCampaignListResponse from a JSON string
mmm_campaign_list_response_instance = MmmCampaignListResponse.from_json(json)
# print the JSON string representation of the object
print(MmmCampaignListResponse.to_json())

# convert the object into a dict
mmm_campaign_list_response_dict = mmm_campaign_list_response_instance.to_dict()
# create an instance of MmmCampaignListResponse from a dict
mmm_campaign_list_response_from_dict = MmmCampaignListResponse.from_dict(mmm_campaign_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


