# AmICitedPromptSourceSignalRow

One cached page feature aligned to every processed cited source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**values** | **List[float]** |  | 
**title** | **str** | Resolve a readable title even for historical cached result rows. | [readonly] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_source_signal_row import AmICitedPromptSourceSignalRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSourceSignalRow from a JSON string
am_i_cited_prompt_source_signal_row_instance = AmICitedPromptSourceSignalRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSourceSignalRow.to_json())

# convert the object into a dict
am_i_cited_prompt_source_signal_row_dict = am_i_cited_prompt_source_signal_row_instance.to_dict()
# create an instance of AmICitedPromptSourceSignalRow from a dict
am_i_cited_prompt_source_signal_row_from_dict = AmICitedPromptSourceSignalRow.from_dict(am_i_cited_prompt_source_signal_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


