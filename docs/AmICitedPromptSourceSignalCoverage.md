# AmICitedPromptSourceSignalCoverage

Counts explaining how much of the cited URL set had cached signals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**observed_urls** | **int** |  | 
**processed_urls** | **int** |  | 
**missing_urls** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_source_signal_coverage import AmICitedPromptSourceSignalCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSourceSignalCoverage from a JSON string
am_i_cited_prompt_source_signal_coverage_instance = AmICitedPromptSourceSignalCoverage.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSourceSignalCoverage.to_json())

# convert the object into a dict
am_i_cited_prompt_source_signal_coverage_dict = am_i_cited_prompt_source_signal_coverage_instance.to_dict()
# create an instance of AmICitedPromptSourceSignalCoverage from a dict
am_i_cited_prompt_source_signal_coverage_from_dict = AmICitedPromptSourceSignalCoverage.from_dict(am_i_cited_prompt_source_signal_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


