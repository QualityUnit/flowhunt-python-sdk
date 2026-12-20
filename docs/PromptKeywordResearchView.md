# PromptKeywordResearchView

What the prompt detail shows: the stored research, or why there is none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**state** | [**PlannerConnectionState**](PlannerConnectionState.md) |  | 
**research** | [**PromptKeywordResearch**](PromptKeywordResearch.md) |  | [optional] 
**refreshable_after** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.prompt_keyword_research_view import PromptKeywordResearchView

# TODO update the JSON string below
json = "{}"
# create an instance of PromptKeywordResearchView from a JSON string
prompt_keyword_research_view_instance = PromptKeywordResearchView.from_json(json)
# print the JSON string representation of the object
print(PromptKeywordResearchView.to_json())

# convert the object into a dict
prompt_keyword_research_view_dict = prompt_keyword_research_view_instance.to_dict()
# create an instance of PromptKeywordResearchView from a dict
prompt_keyword_research_view_from_dict = PromptKeywordResearchView.from_dict(prompt_keyword_research_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


