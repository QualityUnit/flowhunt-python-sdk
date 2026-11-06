# PromptCoverageAnalyzeOwnerResponse

Result of warming and scoring one selected owner page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **str** |  | 
**n_page_vectors** | **int** |  | [optional] [default to 0]
**n_new_page_vectors** | **int** |  | [optional] [default to 0]
**estimated_page_embedding_credits** | **int** |  | [optional] [default to 0]
**recompute** | [**PromptCoverageRecomputeResponse**](PromptCoverageRecomputeResponse.md) |  | 

## Example

```python
from flowhunt.models.prompt_coverage_analyze_owner_response import PromptCoverageAnalyzeOwnerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptCoverageAnalyzeOwnerResponse from a JSON string
prompt_coverage_analyze_owner_response_instance = PromptCoverageAnalyzeOwnerResponse.from_json(json)
# print the JSON string representation of the object
print(PromptCoverageAnalyzeOwnerResponse.to_json())

# convert the object into a dict
prompt_coverage_analyze_owner_response_dict = prompt_coverage_analyze_owner_response_instance.to_dict()
# create an instance of PromptCoverageAnalyzeOwnerResponse from a dict
prompt_coverage_analyze_owner_response_from_dict = PromptCoverageAnalyzeOwnerResponse.from_dict(prompt_coverage_analyze_owner_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


