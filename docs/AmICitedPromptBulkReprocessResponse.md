# AmICitedPromptBulkReprocessResponse

Acknowledges an on-demand reprocess request for many prompts.  ``queued`` counts the prompts a full reprocess was actually enqueued for; ``skipped`` counts the requested prompts left untouched because a run was already in flight (or the id does not exist under this workspace + domain).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**queued** | **int** |  | 
**skipped** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_reprocess_response import AmICitedPromptBulkReprocessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkReprocessResponse from a JSON string
am_i_cited_prompt_bulk_reprocess_response_instance = AmICitedPromptBulkReprocessResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkReprocessResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_reprocess_response_dict = am_i_cited_prompt_bulk_reprocess_response_instance.to_dict()
# create an instance of AmICitedPromptBulkReprocessResponse from a dict
am_i_cited_prompt_bulk_reprocess_response_from_dict = AmICitedPromptBulkReprocessResponse.from_dict(am_i_cited_prompt_bulk_reprocess_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


