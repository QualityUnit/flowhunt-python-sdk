# KeywordResearchHistoryResponse

The caller's latest searches on one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[KeywordResearchSearchSummaryResponse]**](KeywordResearchSearchSummaryResponse.md) |  | 

## Example

```python
from flowhunt.models.keyword_research_history_response import KeywordResearchHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordResearchHistoryResponse from a JSON string
keyword_research_history_response_instance = KeywordResearchHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(KeywordResearchHistoryResponse.to_json())

# convert the object into a dict
keyword_research_history_response_dict = keyword_research_history_response_instance.to_dict()
# create an instance of KeywordResearchHistoryResponse from a dict
keyword_research_history_response_from_dict = KeywordResearchHistoryResponse.from_dict(keyword_research_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


