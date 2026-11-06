# AmICitedPublicArticlePrompt

A tracked prompt an article was generated from (public view).  The query text plus the tracking country and DataForSEO keyword metrics — the \"prompt for which the article was generated\" surfaced on the public view. Metric fields are ``None`` when not yet fetched for the prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **str** |  | 
**country** | **str** |  | [optional] 
**search_volume** | **int** |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_public_article_prompt import AmICitedPublicArticlePrompt

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPublicArticlePrompt from a JSON string
am_i_cited_public_article_prompt_instance = AmICitedPublicArticlePrompt.from_json(json)
# print the JSON string representation of the object
print(AmICitedPublicArticlePrompt.to_json())

# convert the object into a dict
am_i_cited_public_article_prompt_dict = am_i_cited_public_article_prompt_instance.to_dict()
# create an instance of AmICitedPublicArticlePrompt from a dict
am_i_cited_public_article_prompt_from_dict = AmICitedPublicArticlePrompt.from_dict(am_i_cited_public_article_prompt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


