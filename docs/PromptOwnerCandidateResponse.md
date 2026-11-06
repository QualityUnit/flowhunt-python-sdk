# PromptOwnerCandidateResponse

A page that already earns traffic for queries matched to the prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **str** |  | 
**matched_keywords** | [**List[PromptOwnerKeywordEvidenceResponse]**](PromptOwnerKeywordEvidenceResponse.md) |  | 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 
**average_position** | **float** |  | [optional] 
**semantic_score** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.prompt_owner_candidate_response import PromptOwnerCandidateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptOwnerCandidateResponse from a JSON string
prompt_owner_candidate_response_instance = PromptOwnerCandidateResponse.from_json(json)
# print the JSON string representation of the object
print(PromptOwnerCandidateResponse.to_json())

# convert the object into a dict
prompt_owner_candidate_response_dict = prompt_owner_candidate_response_instance.to_dict()
# create an instance of PromptOwnerCandidateResponse from a dict
prompt_owner_candidate_response_from_dict = PromptOwnerCandidateResponse.from_dict(prompt_owner_candidate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


