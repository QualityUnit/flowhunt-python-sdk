# KeywordResearchSearchSummaryResponse

A search without its rows, with a UTC timestamp.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search_id** | **str** |  | 
**source** | [**KeywordResearchSource**](KeywordResearchSource.md) |  | 
**keywords** | **List[str]** |  | 
**country** | **str** |  | 
**language** | **str** |  | 
**row_count** | **int** |  | 
**created_at** | **str** |  | 

## Example

```python
from flowhunt.models.keyword_research_search_summary_response import KeywordResearchSearchSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordResearchSearchSummaryResponse from a JSON string
keyword_research_search_summary_response_instance = KeywordResearchSearchSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(KeywordResearchSearchSummaryResponse.to_json())

# convert the object into a dict
keyword_research_search_summary_response_dict = keyword_research_search_summary_response_instance.to_dict()
# create an instance of KeywordResearchSearchSummaryResponse from a dict
keyword_research_search_summary_response_from_dict = KeywordResearchSearchSummaryResponse.from_dict(keyword_research_search_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


