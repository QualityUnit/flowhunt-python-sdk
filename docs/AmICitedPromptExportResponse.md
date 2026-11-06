# AmICitedPromptExportResponse

Response payload for a prompt's provider-response export report.  ``markdown`` is the full self-contained report (metadata table, fan-out queries, provider summary, per-provider answers) rendered server-side by the prompt export service — the same document article generation consumes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**markdown** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_export_response import AmICitedPromptExportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptExportResponse from a JSON string
am_i_cited_prompt_export_response_instance = AmICitedPromptExportResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptExportResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_export_response_dict = am_i_cited_prompt_export_response_instance.to_dict()
# create an instance of AmICitedPromptExportResponse from a dict
am_i_cited_prompt_export_response_from_dict = AmICitedPromptExportResponse.from_dict(am_i_cited_prompt_export_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


