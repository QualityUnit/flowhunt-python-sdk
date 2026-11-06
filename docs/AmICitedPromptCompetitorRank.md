# AmICitedPromptCompetitorRank

A tracked competitor an AI answer named on one prompt in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**domain** | **str** |  | [optional] 
**mentions** | **int** |  | 
**best_position** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_competitor_rank import AmICitedPromptCompetitorRank

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptCompetitorRank from a JSON string
am_i_cited_prompt_competitor_rank_instance = AmICitedPromptCompetitorRank.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptCompetitorRank.to_json())

# convert the object into a dict
am_i_cited_prompt_competitor_rank_dict = am_i_cited_prompt_competitor_rank_instance.to_dict()
# create an instance of AmICitedPromptCompetitorRank from a dict
am_i_cited_prompt_competitor_rank_from_dict = AmICitedPromptCompetitorRank.from_dict(am_i_cited_prompt_competitor_rank_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


