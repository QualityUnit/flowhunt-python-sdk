# AmICitedArticleResponse

Single AmICited article, with CHAR codes mapped to readable labels.  ``content_md`` is the Markdown body loaded from S3; it is ``None`` in the list view (omitted for speed) and while the article is still generating.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | 
**domain_id** | **str** |  | 
**title** | **str** |  | 
**language** | **str** |  | 
**content_type** | **str** |  | 
**status** | **str** |  | 
**content_md** | **str** |  | [optional] 
**meta_description** | **str** |  | [optional] 
**featured_image_url** | **str** |  | [optional] 
**custom_instructions** | **str** |  | [optional] 
**error_message** | **str** |  | [optional] 
**geo_score** | **int** |  | [optional] 
**word_count** | **int** |  | [optional] 
**tag_id** | **str** |  | [optional] 
**generation_settings** | **Dict[str, object]** |  | [optional] 
**post_type** | [**AmICitedArticlePostType**](AmICitedArticlePostType.md) |  | [optional] 
**public_share_id** | **str** |  | [optional] 
**public_share_consent_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_article_response import AmICitedArticleResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticleResponse from a JSON string
am_i_cited_article_response_instance = AmICitedArticleResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticleResponse.to_json())

# convert the object into a dict
am_i_cited_article_response_dict = am_i_cited_article_response_instance.to_dict()
# create an instance of AmICitedArticleResponse from a dict
am_i_cited_article_response_from_dict = AmICitedArticleResponse.from_dict(am_i_cited_article_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


