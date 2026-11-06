# PromptOwnerCandidateComparisonResponse

Prompt and fan-out proximity across the bounded owner shortlist.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_query_text** | **str** |  | [optional] [default to '']
**pages** | [**List[PromptOwnerCandidateComparisonPageResponse]**](PromptOwnerCandidateComparisonPageResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.prompt_owner_candidate_comparison_response import PromptOwnerCandidateComparisonResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptOwnerCandidateComparisonResponse from a JSON string
prompt_owner_candidate_comparison_response_instance = PromptOwnerCandidateComparisonResponse.from_json(json)
# print the JSON string representation of the object
print(PromptOwnerCandidateComparisonResponse.to_json())

# convert the object into a dict
prompt_owner_candidate_comparison_response_dict = prompt_owner_candidate_comparison_response_instance.to_dict()
# create an instance of PromptOwnerCandidateComparisonResponse from a dict
prompt_owner_candidate_comparison_response_from_dict = PromptOwnerCandidateComparisonResponse.from_dict(prompt_owner_candidate_comparison_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


