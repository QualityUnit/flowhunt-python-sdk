# AmICitedArticlePromptsResponse

Prompts an article was generated from (article-detail side-panel).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedArticlePromptItem]**](AmICitedArticlePromptItem.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_article_prompts_response import AmICitedArticlePromptsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticlePromptsResponse from a JSON string
am_i_cited_article_prompts_response_instance = AmICitedArticlePromptsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticlePromptsResponse.to_json())

# convert the object into a dict
am_i_cited_article_prompts_response_dict = am_i_cited_article_prompts_response_instance.to_dict()
# create an instance of AmICitedArticlePromptsResponse from a dict
am_i_cited_article_prompts_response_from_dict = AmICitedArticlePromptsResponse.from_dict(am_i_cited_article_prompts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


