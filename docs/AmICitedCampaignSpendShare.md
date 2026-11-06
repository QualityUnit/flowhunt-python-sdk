# AmICitedCampaignSpendShare

One campaign's share of window spend.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**spend_micros** | **int** |  | 
**share_of_spend** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_campaign_spend_share import AmICitedCampaignSpendShare

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCampaignSpendShare from a JSON string
am_i_cited_campaign_spend_share_instance = AmICitedCampaignSpendShare.from_json(json)
# print the JSON string representation of the object
print(AmICitedCampaignSpendShare.to_json())

# convert the object into a dict
am_i_cited_campaign_spend_share_dict = am_i_cited_campaign_spend_share_instance.to_dict()
# create an instance of AmICitedCampaignSpendShare from a dict
am_i_cited_campaign_spend_share_from_dict = AmICitedCampaignSpendShare.from_dict(am_i_cited_campaign_spend_share_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


