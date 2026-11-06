# AmICitedPromptResponseHistoryResponse

Browsable per-provider history of scraped AI answers for one prompt.  Runs are ordered newest first; the frontend scrub picks a run and swaps its answer, cited sources and brand mentions into the response panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**prompt_id** | **str** |  | 
**provider** | **str** |  | 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**runs** | [**List[AmICitedPromptResponseRun]**](AmICitedPromptResponseRun.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_response_history_response import AmICitedPromptResponseHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptResponseHistoryResponse from a JSON string
am_i_cited_prompt_response_history_response_instance = AmICitedPromptResponseHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptResponseHistoryResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_response_history_response_dict = am_i_cited_prompt_response_history_response_instance.to_dict()
# create an instance of AmICitedPromptResponseHistoryResponse from a dict
am_i_cited_prompt_response_history_response_from_dict = AmICitedPromptResponseHistoryResponse.from_dict(am_i_cited_prompt_response_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


