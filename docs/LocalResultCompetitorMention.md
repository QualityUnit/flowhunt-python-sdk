# LocalResultCompetitorMention

A competitor brand the answer names.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Brand name. | 
**position** | **int** | Rank among all brands the answer names, 1 &#x3D; first. | [optional] 
**domain** | **str** | Competitor hostname, when known. | [optional] 

## Example

```python
from flowhunt.models.local_result_competitor_mention import LocalResultCompetitorMention

# TODO update the JSON string below
json = "{}"
# create an instance of LocalResultCompetitorMention from a JSON string
local_result_competitor_mention_instance = LocalResultCompetitorMention.from_json(json)
# print the JSON string representation of the object
print(LocalResultCompetitorMention.to_json())

# convert the object into a dict
local_result_competitor_mention_dict = local_result_competitor_mention_instance.to_dict()
# create an instance of LocalResultCompetitorMention from a dict
local_result_competitor_mention_from_dict = LocalResultCompetitorMention.from_dict(local_result_competitor_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


