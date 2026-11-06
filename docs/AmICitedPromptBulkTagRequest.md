# AmICitedPromptBulkTagRequest

Request body to assign (or clear) a tag on multiple AmICited prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**prompt_ids** | **List[str]** | Prompt IDs to tag | 
**tag_id** | **str** | Tag ID to assign; null clears the tag on every prompt | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_tag_request import AmICitedPromptBulkTagRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkTagRequest from a JSON string
am_i_cited_prompt_bulk_tag_request_instance = AmICitedPromptBulkTagRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkTagRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_tag_request_dict = am_i_cited_prompt_bulk_tag_request_instance.to_dict()
# create an instance of AmICitedPromptBulkTagRequest from a dict
am_i_cited_prompt_bulk_tag_request_from_dict = AmICitedPromptBulkTagRequest.from_dict(am_i_cited_prompt_bulk_tag_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


