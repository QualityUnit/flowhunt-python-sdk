# AmICitedPromptEngine

A provider/engine that ran or cited a prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**label** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_engine import AmICitedPromptEngine

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptEngine from a JSON string
am_i_cited_prompt_engine_instance = AmICitedPromptEngine.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptEngine.to_json())

# convert the object into a dict
am_i_cited_prompt_engine_dict = am_i_cited_prompt_engine_instance.to_dict()
# create an instance of AmICitedPromptEngine from a dict
am_i_cited_prompt_engine_from_dict = AmICitedPromptEngine.from_dict(am_i_cited_prompt_engine_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


