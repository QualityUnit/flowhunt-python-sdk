# PromptOwnerCandidateContextResponse

Scope and availability diagnostics for organic owner recommendations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**PromptOwnerCandidateDateRangeResponse**](PromptOwnerCandidateDateRangeResponse.md) |  | 
**platforms** | **List[str]** |  | [optional] 
**organic_data_status** | **str** |  | 
**evidence_truncated** | **bool** |  | [optional] [default to False]
**semantic_pages_status** | **str** |  | 

## Example

```python
from flowhunt.models.prompt_owner_candidate_context_response import PromptOwnerCandidateContextResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptOwnerCandidateContextResponse from a JSON string
prompt_owner_candidate_context_response_instance = PromptOwnerCandidateContextResponse.from_json(json)
# print the JSON string representation of the object
print(PromptOwnerCandidateContextResponse.to_json())

# convert the object into a dict
prompt_owner_candidate_context_response_dict = prompt_owner_candidate_context_response_instance.to_dict()
# create an instance of PromptOwnerCandidateContextResponse from a dict
prompt_owner_candidate_context_response_from_dict = PromptOwnerCandidateContextResponse.from_dict(prompt_owner_candidate_context_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


