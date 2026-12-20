# AmICitedMetaCampaignScope

Which of the mapped accounts' campaigns the domain imports.  A campaign is the domain's by the first match of: listed in ``include_campaign_ids``; listed in ``exclude_campaign_ids`` (then not); its name matching ``name_pattern`` (a case-insensitive regular expression); its ads linking to the domain's website when ``match_landing_domain``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name_pattern** | **str** |  | [optional] 
**match_landing_domain** | **bool** |  | [optional] [default to False]
**include_campaign_ids** | **List[str]** |  | [optional] 
**exclude_campaign_ids** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_meta_campaign_scope import AmICitedMetaCampaignScope

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetaCampaignScope from a JSON string
am_i_cited_meta_campaign_scope_instance = AmICitedMetaCampaignScope.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetaCampaignScope.to_json())

# convert the object into a dict
am_i_cited_meta_campaign_scope_dict = am_i_cited_meta_campaign_scope_instance.to_dict()
# create an instance of AmICitedMetaCampaignScope from a dict
am_i_cited_meta_campaign_scope_from_dict = AmICitedMetaCampaignScope.from_dict(am_i_cited_meta_campaign_scope_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


