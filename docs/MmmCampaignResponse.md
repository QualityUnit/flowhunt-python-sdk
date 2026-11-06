# MmmCampaignResponse

One ad campaign a platform can be split by, with its weekly coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**campaign_id** | **str** |  | 
**name** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**currencies** | **List[str]** |  | 
**first_date** | **date** |  | 
**last_date** | **date** |  | 
**active_weeks** | **List[date]** |  | 
**measurable_alone** | **bool** |  | 

## Example

```python
from flowhunt.models.mmm_campaign_response import MmmCampaignResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmCampaignResponse from a JSON string
mmm_campaign_response_instance = MmmCampaignResponse.from_json(json)
# print the JSON string representation of the object
print(MmmCampaignResponse.to_json())

# convert the object into a dict
mmm_campaign_response_dict = mmm_campaign_response_instance.to_dict()
# create an instance of MmmCampaignResponse from a dict
mmm_campaign_response_from_dict = MmmCampaignResponse.from_dict(mmm_campaign_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


