# PromptKeywordResearch

The top Keyword Planner ideas for one tracked prompt, as last researched.  Related Google search demand for the prompt's topic, never a measure of how often the prompt itself is asked of an AI engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**status** | [**PromptResearchStatus**](PromptResearchStatus.md) |  | 
**seed_keywords** | **List[str]** |  | 
**targeting** | [**PlannerTargetingEcho**](PlannerTargetingEcho.md) |  | 
**currency_code** | **str** |  | [optional] 
**fetched_at** | **datetime** |  | 
**keywords** | [**List[KeywordIdeaRow]**](KeywordIdeaRow.md) |  | [optional] 

## Example

```python
from flowhunt.models.prompt_keyword_research import PromptKeywordResearch

# TODO update the JSON string below
json = "{}"
# create an instance of PromptKeywordResearch from a JSON string
prompt_keyword_research_instance = PromptKeywordResearch.from_json(json)
# print the JSON string representation of the object
print(PromptKeywordResearch.to_json())

# convert the object into a dict
prompt_keyword_research_dict = prompt_keyword_research_instance.to_dict()
# create an instance of PromptKeywordResearch from a dict
prompt_keyword_research_from_dict = PromptKeywordResearch.from_dict(prompt_keyword_research_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


