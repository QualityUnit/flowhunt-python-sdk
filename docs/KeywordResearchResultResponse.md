# KeywordResearchResultResponse

A search with every researched keyword.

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
**rows** | [**List[KeywordResearchRow]**](KeywordResearchRow.md) |  | 

## Example

```python
from flowhunt.models.keyword_research_result_response import KeywordResearchResultResponse

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordResearchResultResponse from a JSON string
keyword_research_result_response_instance = KeywordResearchResultResponse.from_json(json)
# print the JSON string representation of the object
print(KeywordResearchResultResponse.to_json())

# convert the object into a dict
keyword_research_result_response_dict = keyword_research_result_response_instance.to_dict()
# create an instance of KeywordResearchResultResponse from a dict
keyword_research_result_response_from_dict = KeywordResearchResultResponse.from_dict(keyword_research_result_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


