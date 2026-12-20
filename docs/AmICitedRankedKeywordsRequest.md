# AmICitedRankedKeywordsRequest

Request body to fetch the keywords a URL ranks for in Google organic.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | URL (or domain) to analyze | 
**country** | **str** | ISO alpha-2 tracking country | [optional] [default to 'US']
**limit** | **int** | Maximum number of ranked keywords to return | [optional] [default to 100]
**transactional_domain** | **bool** | Find transactional organic keywords across the domain | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_ranked_keywords_request import AmICitedRankedKeywordsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedRankedKeywordsRequest from a JSON string
am_i_cited_ranked_keywords_request_instance = AmICitedRankedKeywordsRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedRankedKeywordsRequest.to_json())

# convert the object into a dict
am_i_cited_ranked_keywords_request_dict = am_i_cited_ranked_keywords_request_instance.to_dict()
# create an instance of AmICitedRankedKeywordsRequest from a dict
am_i_cited_ranked_keywords_request_from_dict = AmICitedRankedKeywordsRequest.from_dict(am_i_cited_ranked_keywords_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


