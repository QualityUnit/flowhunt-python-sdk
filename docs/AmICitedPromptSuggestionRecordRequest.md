# AmICitedPromptSuggestionRecordRequest

Request body to record an observed AmICited prompt suggestion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**source_type** | **str** |  | 
**seen_at** | **datetime** |  | [optional] 
**prompt_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_suggestion_record_request import AmICitedPromptSuggestionRecordRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptSuggestionRecordRequest from a JSON string
am_i_cited_prompt_suggestion_record_request_instance = AmICitedPromptSuggestionRecordRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptSuggestionRecordRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_suggestion_record_request_dict = am_i_cited_prompt_suggestion_record_request_instance.to_dict()
# create an instance of AmICitedPromptSuggestionRecordRequest from a dict
am_i_cited_prompt_suggestion_record_request_from_dict = AmICitedPromptSuggestionRecordRequest.from_dict(am_i_cited_prompt_suggestion_record_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


