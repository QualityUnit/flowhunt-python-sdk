# AmICitedArticleUpdateRequest

Request body for an editor save — every field is optional.  The editor patches whichever fields changed (title / Markdown body / SEO meta / lifecycle status); the body is written to S3 server-side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**content_md** | **str** |  | [optional] 
**meta_description** | **str** |  | [optional] 
**status** | **str** | Lifecycle status label (e.g. &#39;draft&#39;, &#39;published&#39;) | [optional] 
**tag_id** | **str** | Workspace tag (category); send null to clear an existing tag | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_article_update_request import AmICitedArticleUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticleUpdateRequest from a JSON string
am_i_cited_article_update_request_instance = AmICitedArticleUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticleUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_article_update_request_dict = am_i_cited_article_update_request_instance.to_dict()
# create an instance of AmICitedArticleUpdateRequest from a dict
am_i_cited_article_update_request_from_dict = AmICitedArticleUpdateRequest.from_dict(am_i_cited_article_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


