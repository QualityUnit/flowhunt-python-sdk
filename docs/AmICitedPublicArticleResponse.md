# AmICitedPublicArticleResponse

Publicly-shared article view (no workspace/domain/session fields).  Only fields safe to expose to unauthenticated readers are included: the title, meta description, Markdown body, language, updated-at stamp, and the tracked prompts the article was generated from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**language** | **str** |  | 
**content_md** | **str** |  | [optional] 
**meta_description** | **str** |  | [optional] 
**featured_image_url** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**updated_at** | **datetime** |  | 
**prompts** | [**List[AmICitedPublicArticlePrompt]**](AmICitedPublicArticlePrompt.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_public_article_response import AmICitedPublicArticleResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPublicArticleResponse from a JSON string
am_i_cited_public_article_response_instance = AmICitedPublicArticleResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPublicArticleResponse.to_json())

# convert the object into a dict
am_i_cited_public_article_response_dict = am_i_cited_public_article_response_instance.to_dict()
# create an instance of AmICitedPublicArticleResponse from a dict
am_i_cited_public_article_response_from_dict = AmICitedPublicArticleResponse.from_dict(am_i_cited_public_article_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


