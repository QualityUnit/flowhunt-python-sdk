# AmICitedArticlePromptItem

Compact prompt view used by the article-detail \"source prompts\" list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**domain_id** | **str** |  | 
**content** | **str** |  | 
**tag_id** | **str** |  | [optional] 
**search_volume** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_article_prompt_item import AmICitedArticlePromptItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticlePromptItem from a JSON string
am_i_cited_article_prompt_item_instance = AmICitedArticlePromptItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticlePromptItem.to_json())

# convert the object into a dict
am_i_cited_article_prompt_item_dict = am_i_cited_article_prompt_item_instance.to_dict()
# create an instance of AmICitedArticlePromptItem from a dict
am_i_cited_article_prompt_item_from_dict = AmICitedArticlePromptItem.from_dict(am_i_cited_article_prompt_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


