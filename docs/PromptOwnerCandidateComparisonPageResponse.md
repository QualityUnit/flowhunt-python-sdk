# PromptOwnerCandidateComparisonPageResponse

Cache-only semantic proximity for one shortlisted owner page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **str** |  | 
**prompt_similarity** | **float** |  | [optional] 
**fanout_similarities** | **Dict[str, float]** |  | [optional] 
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 
**organic_average_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.prompt_owner_candidate_comparison_page_response import PromptOwnerCandidateComparisonPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptOwnerCandidateComparisonPageResponse from a JSON string
prompt_owner_candidate_comparison_page_response_instance = PromptOwnerCandidateComparisonPageResponse.from_json(json)
# print the JSON string representation of the object
print(PromptOwnerCandidateComparisonPageResponse.to_json())

# convert the object into a dict
prompt_owner_candidate_comparison_page_response_dict = prompt_owner_candidate_comparison_page_response_instance.to_dict()
# create an instance of PromptOwnerCandidateComparisonPageResponse from a dict
prompt_owner_candidate_comparison_page_response_from_dict = PromptOwnerCandidateComparisonPageResponse.from_dict(prompt_owner_candidate_comparison_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


