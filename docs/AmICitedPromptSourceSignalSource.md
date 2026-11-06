# AmICitedPromptSourceSignalSource

One cited URL with cached page signals and merged citation context.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**title** | **str** |  | [optional] [default to '']
**rank** | **object** |  | [optional] 
**is_page** | **bool** |  | [optional] [default to False]
**is_owned** | **bool** |  | 
**providers** | **List[str]** |  | 
**citations** | **int** |  | 
**avg_position** | **float** |  | [optional] 
**measured_at** | **datetime** |  | [optional] 
**analysis_language** | **str** |  | [optional] 
**analysis_method** | **str** |  | [optional] 
**text_analysis_eligible_word_count** | **int** |  | [optional] 
**text_signal_unavailable_reasons** | **Dict[str, str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_source_signal_source import AmICitedPromptSourceSignalSource

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSourceSignalSource from a JSON string
am_i_cited_prompt_source_signal_source_instance = AmICitedPromptSourceSignalSource.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSourceSignalSource.to_json())

# convert the object into a dict
am_i_cited_prompt_source_signal_source_dict = am_i_cited_prompt_source_signal_source_instance.to_dict()
# create an instance of AmICitedPromptSourceSignalSource from a dict
am_i_cited_prompt_source_signal_source_from_dict = AmICitedPromptSourceSignalSource.from_dict(am_i_cited_prompt_source_signal_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


