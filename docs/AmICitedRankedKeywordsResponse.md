# AmICitedRankedKeywordsResponse

Ranked keywords for a URL (not persisted).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | [**List[AmICitedRankedKeywordResponse]**](AmICitedRankedKeywordResponse.md) |  | [optional] 
**source_url** | **str** |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ranked_keywords_response import AmICitedRankedKeywordsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedRankedKeywordsResponse from a JSON string
am_i_cited_ranked_keywords_response_instance = AmICitedRankedKeywordsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedRankedKeywordsResponse.to_json())

# convert the object into a dict
am_i_cited_ranked_keywords_response_dict = am_i_cited_ranked_keywords_response_instance.to_dict()
# create an instance of AmICitedRankedKeywordsResponse from a dict
am_i_cited_ranked_keywords_response_from_dict = AmICitedRankedKeywordsResponse.from_dict(am_i_cited_ranked_keywords_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


