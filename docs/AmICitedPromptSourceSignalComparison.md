# AmICitedPromptSourceSignalComparison

Best-effort cached page signals for the prompt's cited URLs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**List[AmICitedPromptSourceSignalSource]**](AmICitedPromptSourceSignalSource.md) |  | 
**rows** | [**List[AmICitedPromptSourceSignalRow]**](AmICitedPromptSourceSignalRow.md) |  | 
**coverage** | [**AmICitedPromptSourceSignalCoverage**](AmICitedPromptSourceSignalCoverage.md) |  | 
**unmeasured** | [**List[AmICitedPromptSourceUnmeasured]**](AmICitedPromptSourceUnmeasured.md) |  | [optional] 
**unavailable** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_source_signal_comparison import AmICitedPromptSourceSignalComparison

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSourceSignalComparison from a JSON string
am_i_cited_prompt_source_signal_comparison_instance = AmICitedPromptSourceSignalComparison.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSourceSignalComparison.to_json())

# convert the object into a dict
am_i_cited_prompt_source_signal_comparison_dict = am_i_cited_prompt_source_signal_comparison_instance.to_dict()
# create an instance of AmICitedPromptSourceSignalComparison from a dict
am_i_cited_prompt_source_signal_comparison_from_dict = AmICitedPromptSourceSignalComparison.from_dict(am_i_cited_prompt_source_signal_comparison_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


