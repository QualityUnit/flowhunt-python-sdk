# AmICitedPromptArticleItem

Compact article view used by the prompt-detail \"generated articles\" list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | 
**domain_id** | **str** |  | 
**title** | **str** |  | 
**meta_description** | **str** |  | [optional] 
**status** | **str** |  | 
**tag_id** | **str** |  | [optional] 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_article_item import AmICitedPromptArticleItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptArticleItem from a JSON string
am_i_cited_prompt_article_item_instance = AmICitedPromptArticleItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptArticleItem.to_json())

# convert the object into a dict
am_i_cited_prompt_article_item_dict = am_i_cited_prompt_article_item_instance.to_dict()
# create an instance of AmICitedPromptArticleItem from a dict
am_i_cited_prompt_article_item_from_dict = AmICitedPromptArticleItem.from_dict(am_i_cited_prompt_article_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


