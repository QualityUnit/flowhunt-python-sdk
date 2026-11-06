# AmICitedPromptDetailMention

A host's aggregated mention share across a prompt's responses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**domain** | **str** |  | [optional] 
**share** | **float** |  | 
**avg_pos** | **float** |  | [optional] 
**is_you** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_mention import AmICitedPromptDetailMention

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailMention from a JSON string
am_i_cited_prompt_detail_mention_instance = AmICitedPromptDetailMention.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailMention.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_mention_dict = am_i_cited_prompt_detail_mention_instance.to_dict()
# create an instance of AmICitedPromptDetailMention from a dict
am_i_cited_prompt_detail_mention_from_dict = AmICitedPromptDetailMention.from_dict(am_i_cited_prompt_detail_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


