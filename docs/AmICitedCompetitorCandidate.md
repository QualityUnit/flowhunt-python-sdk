# AmICitedCompetitorCandidate

One untracked brand that AI answers name beside the tracked ones (#9844).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**domain** | **str** |  | [optional] 
**entity_type** | **str** |  | [optional] 
**mentions** | **int** |  | 
**answers** | **int** |  | 
**co_cited_answers** | **int** |  | 
**prompt_count** | **int** |  | 
**providers** | **List[str]** |  | 
**products** | **List[str]** |  | 
**prompts** | [**List[AmICitedCompetitorCandidatePrompt]**](AmICitedCompetitorCandidatePrompt.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_competitor_candidate import AmICitedCompetitorCandidate

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorCandidate from a JSON string
am_i_cited_competitor_candidate_instance = AmICitedCompetitorCandidate.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorCandidate.to_json())

# convert the object into a dict
am_i_cited_competitor_candidate_dict = am_i_cited_competitor_candidate_instance.to_dict()
# create an instance of AmICitedCompetitorCandidate from a dict
am_i_cited_competitor_candidate_from_dict = AmICitedCompetitorCandidate.from_dict(am_i_cited_competitor_candidate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


