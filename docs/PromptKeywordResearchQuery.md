# PromptKeywordResearchQuery

Which tracked prompt's Keyword Planner research to read or run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**prompt_id** | **str** |  | 

## Example

```python
from flowhunt.models.prompt_keyword_research_query import PromptKeywordResearchQuery

# TODO update the JSON string below
json = "{}"
# create an instance of PromptKeywordResearchQuery from a JSON string
prompt_keyword_research_query_instance = PromptKeywordResearchQuery.from_json(json)
# print the JSON string representation of the object
print(PromptKeywordResearchQuery.to_json())

# convert the object into a dict
prompt_keyword_research_query_dict = prompt_keyword_research_query_instance.to_dict()
# create an instance of PromptKeywordResearchQuery from a dict
prompt_keyword_research_query_from_dict = PromptKeywordResearchQuery.from_dict(prompt_keyword_research_query_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


