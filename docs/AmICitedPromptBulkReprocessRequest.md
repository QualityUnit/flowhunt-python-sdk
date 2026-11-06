# AmICitedPromptBulkReprocessRequest

Request body to trigger an on-demand reprocess of multiple prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**prompt_ids** | **List[str]** | Prompt IDs to reprocess | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_reprocess_request import AmICitedPromptBulkReprocessRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkReprocessRequest from a JSON string
am_i_cited_prompt_bulk_reprocess_request_instance = AmICitedPromptBulkReprocessRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkReprocessRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_reprocess_request_dict = am_i_cited_prompt_bulk_reprocess_request_instance.to_dict()
# create an instance of AmICitedPromptBulkReprocessRequest from a dict
am_i_cited_prompt_bulk_reprocess_request_from_dict = AmICitedPromptBulkReprocessRequest.from_dict(am_i_cited_prompt_bulk_reprocess_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


