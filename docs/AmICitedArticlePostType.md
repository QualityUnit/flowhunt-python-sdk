# AmICitedArticlePostType

The Brand Book post type an article was written from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**title** | **str** |  | 
**brand_book_as_of** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_article_post_type import AmICitedArticlePostType

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticlePostType from a JSON string
am_i_cited_article_post_type_instance = AmICitedArticlePostType.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticlePostType.to_json())

# convert the object into a dict
am_i_cited_article_post_type_dict = am_i_cited_article_post_type_instance.to_dict()
# create an instance of AmICitedArticlePostType from a dict
am_i_cited_article_post_type_from_dict = AmICitedArticlePostType.from_dict(am_i_cited_article_post_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


