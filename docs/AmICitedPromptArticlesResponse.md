# AmICitedPromptArticlesResponse

Articles generated from a prompt (prompt-detail side-panel).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedPromptArticleItem]**](AmICitedPromptArticleItem.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_articles_response import AmICitedPromptArticlesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptArticlesResponse from a JSON string
am_i_cited_prompt_articles_response_instance = AmICitedPromptArticlesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptArticlesResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_articles_response_dict = am_i_cited_prompt_articles_response_instance.to_dict()
# create an instance of AmICitedPromptArticlesResponse from a dict
am_i_cited_prompt_articles_response_from_dict = AmICitedPromptArticlesResponse.from_dict(am_i_cited_prompt_articles_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


