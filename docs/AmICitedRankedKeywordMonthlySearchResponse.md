# AmICitedRankedKeywordMonthlySearchResponse

Google search volume of a ranked keyword in one calendar month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**year** | **int** |  | 
**month** | **int** |  | 
**search_volume** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ranked_keyword_monthly_search_response import AmICitedRankedKeywordMonthlySearchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedRankedKeywordMonthlySearchResponse from a JSON string
am_i_cited_ranked_keyword_monthly_search_response_instance = AmICitedRankedKeywordMonthlySearchResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedRankedKeywordMonthlySearchResponse.to_json())

# convert the object into a dict
am_i_cited_ranked_keyword_monthly_search_response_dict = am_i_cited_ranked_keyword_monthly_search_response_instance.to_dict()
# create an instance of AmICitedRankedKeywordMonthlySearchResponse from a dict
am_i_cited_ranked_keyword_monthly_search_response_from_dict = AmICitedRankedKeywordMonthlySearchResponse.from_dict(am_i_cited_ranked_keyword_monthly_search_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


