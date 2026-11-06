# PromptCoverageEntryResponse

One fan-out sub-question's coverage verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fan_out_query_id** | **str** |  | 
**query_text** | **str** |  | 
**state** | [**AmICitedCoverageState**](AmICitedCoverageState.md) |  | 
**best_page_url** | **str** |  | [optional] 
**similarity** | **float** |  | [optional] [default to 0.0]

## Example

```python
from flowhunt.models.prompt_coverage_entry_response import PromptCoverageEntryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptCoverageEntryResponse from a JSON string
prompt_coverage_entry_response_instance = PromptCoverageEntryResponse.from_json(json)
# print the JSON string representation of the object
print(PromptCoverageEntryResponse.to_json())

# convert the object into a dict
prompt_coverage_entry_response_dict = prompt_coverage_entry_response_instance.to_dict()
# create an instance of PromptCoverageEntryResponse from a dict
prompt_coverage_entry_response_from_dict = PromptCoverageEntryResponse.from_dict(prompt_coverage_entry_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


