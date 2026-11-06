# MmmCampaignNameRule

Select an ad platform's campaigns by their latest name, ignoring case.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operator** | **str** |  | 
**value** | **str** |  | 

## Example

```python
from flowhunt.models.mmm_campaign_name_rule import MmmCampaignNameRule

# TODO update the JSON string below
json = "{}"
# create an instance of MmmCampaignNameRule from a JSON string
mmm_campaign_name_rule_instance = MmmCampaignNameRule.from_json(json)
# print the JSON string representation of the object
print(MmmCampaignNameRule.to_json())

# convert the object into a dict
mmm_campaign_name_rule_dict = mmm_campaign_name_rule_instance.to_dict()
# create an instance of MmmCampaignNameRule from a dict
mmm_campaign_name_rule_from_dict = MmmCampaignNameRule.from_dict(mmm_campaign_name_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


