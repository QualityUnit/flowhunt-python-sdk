# AmICitedRecentMention

One row from amicited_sources where the brand-domain was cited.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_id** | **str** |  | 
**prompt_id** | **str** |  | 
**provider** | **str** |  | 
**url** | **str** |  | 
**domain_name** | **str** |  | 
**title** | **str** |  | [optional] 
**position** | **int** |  | [optional] 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_recent_mention import AmICitedRecentMention

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedRecentMention from a JSON string
am_i_cited_recent_mention_instance = AmICitedRecentMention.from_json(json)
# print the JSON string representation of the object
print(AmICitedRecentMention.to_json())

# convert the object into a dict
am_i_cited_recent_mention_dict = am_i_cited_recent_mention_instance.to_dict()
# create an instance of AmICitedRecentMention from a dict
am_i_cited_recent_mention_from_dict = AmICitedRecentMention.from_dict(am_i_cited_recent_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


