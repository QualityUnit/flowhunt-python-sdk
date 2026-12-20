# AmICitedMetaCampaignScopeRequest

The scope to save, or to preview; null means every campaign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | [**AmICitedMetaCampaignScope**](AmICitedMetaCampaignScope.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_meta_campaign_scope_request import AmICitedMetaCampaignScopeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetaCampaignScopeRequest from a JSON string
am_i_cited_meta_campaign_scope_request_instance = AmICitedMetaCampaignScopeRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetaCampaignScopeRequest.to_json())

# convert the object into a dict
am_i_cited_meta_campaign_scope_request_dict = am_i_cited_meta_campaign_scope_request_instance.to_dict()
# create an instance of AmICitedMetaCampaignScopeRequest from a dict
am_i_cited_meta_campaign_scope_request_from_dict = AmICitedMetaCampaignScopeRequest.from_dict(am_i_cited_meta_campaign_scope_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


