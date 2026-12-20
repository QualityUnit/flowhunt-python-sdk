# KeywordResearchRow

Metrics of one researched keyword.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**search_volume** | **int** |  | [optional] 
**monthly_searches** | [**List[KeywordMonthlySearch]**](KeywordMonthlySearch.md) |  | [optional] 
**keyword_difficulty** | **int** |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **str** |  | [optional] 
**competition_index** | **int** |  | [optional] 
**low_top_of_page_bid** | **float** |  | [optional] 
**high_top_of_page_bid** | **float** |  | [optional] 
**currency_code** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_research_row import KeywordResearchRow

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordResearchRow from a JSON string
keyword_research_row_instance = KeywordResearchRow.from_json(json)
# print the JSON string representation of the object
print(KeywordResearchRow.to_json())

# convert the object into a dict
keyword_research_row_dict = keyword_research_row_instance.to_dict()
# create an instance of KeywordResearchRow from a dict
keyword_research_row_from_dict = KeywordResearchRow.from_dict(keyword_research_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


