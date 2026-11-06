# AmICitedArticleListResponse

Paginated list of AmICited articles for a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedArticleResponse]**](AmICitedArticleResponse.md) |  | 
**total** | **int** |  | 
**monthly_count** | **int** | Number of articles created this month in the workspace | 

## Example

```python
from flowhunt.models.am_i_cited_article_list_response import AmICitedArticleListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticleListResponse from a JSON string
am_i_cited_article_list_response_instance = AmICitedArticleListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticleListResponse.to_json())

# convert the object into a dict
am_i_cited_article_list_response_dict = am_i_cited_article_list_response_instance.to_dict()
# create an instance of AmICitedArticleListResponse from a dict
am_i_cited_article_list_response_from_dict = AmICitedArticleListResponse.from_dict(am_i_cited_article_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


