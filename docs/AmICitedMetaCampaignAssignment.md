# AmICitedMetaCampaignAssignment

One campaign: whether this domain imports it, why, and who else does.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**name** | **str** |  | 
**account_id** | **str** |  | 
**status** | **str** |  | [optional] 
**landing_hosts** | **List[str]** |  | 
**match** | [**CampaignMatch**](CampaignMatch.md) | all (no scope), manual_include, manual_exclude, name, landing or none | 
**imported** | **bool** |  | 
**other_domains** | [**List[AmICitedMetaCampaignOtherDomain]**](AmICitedMetaCampaignOtherDomain.md) |  | 
**unassigned** | **bool** | No domain of the workspace imports this campaign&#39;s spend | 

## Example

```python
from flowhunt.models.am_i_cited_meta_campaign_assignment import AmICitedMetaCampaignAssignment

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetaCampaignAssignment from a JSON string
am_i_cited_meta_campaign_assignment_instance = AmICitedMetaCampaignAssignment.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetaCampaignAssignment.to_json())

# convert the object into a dict
am_i_cited_meta_campaign_assignment_dict = am_i_cited_meta_campaign_assignment_instance.to_dict()
# create an instance of AmICitedMetaCampaignAssignment from a dict
am_i_cited_meta_campaign_assignment_from_dict = AmICitedMetaCampaignAssignment.from_dict(am_i_cited_meta_campaign_assignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


