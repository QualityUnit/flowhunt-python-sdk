# PromptCoverageResponse

Stored ownership + fan-out coverage for one prompt.  ``gaps`` is the brief-generator input: the not-fully-covered sub-questions in the same weakest-first order as ``coverage``, each with its score and the page (if any) that comes closest — structured data, never prose.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | [**PromptOwnerResponse**](PromptOwnerResponse.md) |  | 
**coverage** | [**List[PromptCoverageEntryResponse]**](PromptCoverageEntryResponse.md) |  | [optional] 
**gaps** | [**List[PromptCoverageEntryResponse]**](PromptCoverageEntryResponse.md) |  | [optional] 
**new_page_candidates** | [**List[NewPageCandidateResponse]**](NewPageCandidateResponse.md) |  | [optional] 
**thresholds** | [**CoverageThresholdsResponse**](CoverageThresholdsResponse.md) |  | 
**transform_version** | **str** |  | 
**computed_at** | **str** |  | [optional] 
**is_stale** | **bool** |  | [optional] [default to True]
**owner_candidates** | [**List[PromptOwnerCandidateResponse]**](PromptOwnerCandidateResponse.md) |  | [optional] 
**owner_candidate_comparison** | [**PromptOwnerCandidateComparisonResponse**](PromptOwnerCandidateComparisonResponse.md) |  | [optional] 
**owner_candidate_context** | [**PromptOwnerCandidateContextResponse**](PromptOwnerCandidateContextResponse.md) |  | 

## Example

```python
from flowhunt.models.prompt_coverage_response import PromptCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptCoverageResponse from a JSON string
prompt_coverage_response_instance = PromptCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(PromptCoverageResponse.to_json())

# convert the object into a dict
prompt_coverage_response_dict = prompt_coverage_response_instance.to_dict()
# create an instance of PromptCoverageResponse from a dict
prompt_coverage_response_from_dict = PromptCoverageResponse.from_dict(prompt_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


