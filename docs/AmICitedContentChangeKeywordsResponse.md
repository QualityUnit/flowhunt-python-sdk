# AmICitedContentChangeKeywordsResponse

What one changed page ranked for either side of its change.  ``after_keywords`` is null until the after window is complete. ``gained`` and ``lost`` are capped, largest by impressions first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**changed_on** | **date** |  | 
**impact_days** | **int** |  | 
**before_keywords** | **int** |  | [optional] [default to 0]
**after_keywords** | **int** |  | [optional] 
**days** | [**List[AmICitedContentChangeKeywordDayResponse]**](AmICitedContentChangeKeywordDayResponse.md) |  | [optional] 
**gained** | [**List[AmICitedContentChangeKeywordResponse]**](AmICitedContentChangeKeywordResponse.md) |  | [optional] 
**lost** | [**List[AmICitedContentChangeKeywordResponse]**](AmICitedContentChangeKeywordResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_keywords_response import AmICitedContentChangeKeywordsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeKeywordsResponse from a JSON string
am_i_cited_content_change_keywords_response_instance = AmICitedContentChangeKeywordsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeKeywordsResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_keywords_response_dict = am_i_cited_content_change_keywords_response_instance.to_dict()
# create an instance of AmICitedContentChangeKeywordsResponse from a dict
am_i_cited_content_change_keywords_response_from_dict = AmICitedContentChangeKeywordsResponse.from_dict(am_i_cited_content_change_keywords_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


