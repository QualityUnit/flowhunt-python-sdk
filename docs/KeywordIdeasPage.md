# KeywordIdeasPage

One page of keyword ideas and how it was produced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provenance** | [**PlannerProvenance**](PlannerProvenance.md) |  | 
**seed_keywords** | **List[str]** |  | 
**seed_url** | **str** |  | [optional] 
**items** | [**List[KeywordIdeaRow]**](KeywordIdeaRow.md) |  | 
**excluded_count** | **int** |  | [optional] [default to 0]
**next_page_token** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_ideas_page import KeywordIdeasPage

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordIdeasPage from a JSON string
keyword_ideas_page_instance = KeywordIdeasPage.from_json(json)
# print the JSON string representation of the object
print(KeywordIdeasPage.to_json())

# convert the object into a dict
keyword_ideas_page_dict = keyword_ideas_page_instance.to_dict()
# create an instance of KeywordIdeasPage from a dict
keyword_ideas_page_from_dict = KeywordIdeasPage.from_dict(keyword_ideas_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


