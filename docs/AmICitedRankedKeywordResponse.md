# AmICitedRankedKeywordResponse

One keyword a target ranks for in Google organic, with its SEO metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**search_volume** | **int** |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 
**competition_level** | **str** |  | [optional] 
**keyword_difficulty** | **int** |  | [optional] 
**rank_absolute** | **int** |  | [optional] 
**rank_group** | **int** |  | [optional] 
**etv** | **float** |  | [optional] 
**ranked_url** | **str** |  | [optional] 
**search_intent** | **str** |  | [optional] 
**monthly_searches** | [**List[AmICitedRankedKeywordMonthlySearchResponse]**](AmICitedRankedKeywordMonthlySearchResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ranked_keyword_response import AmICitedRankedKeywordResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedRankedKeywordResponse from a JSON string
am_i_cited_ranked_keyword_response_instance = AmICitedRankedKeywordResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedRankedKeywordResponse.to_json())

# convert the object into a dict
am_i_cited_ranked_keyword_response_dict = am_i_cited_ranked_keyword_response_instance.to_dict()
# create an instance of AmICitedRankedKeywordResponse from a dict
am_i_cited_ranked_keyword_response_from_dict = AmICitedRankedKeywordResponse.from_dict(am_i_cited_ranked_keyword_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


