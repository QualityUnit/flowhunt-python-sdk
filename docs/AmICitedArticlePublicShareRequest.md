# AmICitedArticlePublicShareRequest

Request body toggling public-share consent for an article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | When true, mint (or keep) a public-share token; when false, revoke consent and clear the token. | 

## Example

```python
from flowhunt.models.am_i_cited_article_public_share_request import AmICitedArticlePublicShareRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticlePublicShareRequest from a JSON string
am_i_cited_article_public_share_request_instance = AmICitedArticlePublicShareRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticlePublicShareRequest.to_json())

# convert the object into a dict
am_i_cited_article_public_share_request_dict = am_i_cited_article_public_share_request_instance.to_dict()
# create an instance of AmICitedArticlePublicShareRequest from a dict
am_i_cited_article_public_share_request_from_dict = AmICitedArticlePublicShareRequest.from_dict(am_i_cited_article_public_share_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


