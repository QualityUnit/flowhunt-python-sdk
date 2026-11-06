# AmICitedContentChangeKeywordResponse

One query a changed page was shown for, before and after the change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**before_impressions** | **int** |  | [optional] [default to 0]
**after_impressions** | **int** |  | [optional] [default to 0]
**before_clicks** | **int** |  | [optional] [default to 0]
**after_clicks** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_content_change_keyword_response import AmICitedContentChangeKeywordResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeKeywordResponse from a JSON string
am_i_cited_content_change_keyword_response_instance = AmICitedContentChangeKeywordResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeKeywordResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_keyword_response_dict = am_i_cited_content_change_keyword_response_instance.to_dict()
# create an instance of AmICitedContentChangeKeywordResponse from a dict
am_i_cited_content_change_keyword_response_from_dict = AmICitedContentChangeKeywordResponse.from_dict(am_i_cited_content_change_keyword_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


