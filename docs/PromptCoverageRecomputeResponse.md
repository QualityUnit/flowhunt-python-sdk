# PromptCoverageRecomputeResponse

Outcome of a recompute request.  ``status`` is ``recomputed`` when work was done and ``skipped`` when every input was already current — a repeat click costs nothing.  The owner and the coverage rows themselves are not repeated here: the client re-reads ``GET /coverage`` once the mutation settles, so a second copy of those shapes would only be one more thing to keep in sync.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**n_queries** | **int** |  | [optional] [default to 0]
**n_candidate_pages** | **int** |  | [optional] [default to 0]
**credits_charged** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.prompt_coverage_recompute_response import PromptCoverageRecomputeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptCoverageRecomputeResponse from a JSON string
prompt_coverage_recompute_response_instance = PromptCoverageRecomputeResponse.from_json(json)
# print the JSON string representation of the object
print(PromptCoverageRecomputeResponse.to_json())

# convert the object into a dict
prompt_coverage_recompute_response_dict = prompt_coverage_recompute_response_instance.to_dict()
# create an instance of PromptCoverageRecomputeResponse from a dict
prompt_coverage_recompute_response_from_dict = PromptCoverageRecomputeResponse.from_dict(prompt_coverage_recompute_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


