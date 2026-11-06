# AmICitedPromptBulkProvidersRequest

Request body to set the scraper-provider allow-list on many prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**prompt_ids** | **List[str]** | Prompt IDs to update | 
**providers** | **List[str]** | Scraper-provider allow-list to apply to every prompt. Null clears the list (falls back to all enabled providers); an empty list is invalid. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_providers_request import AmICitedPromptBulkProvidersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkProvidersRequest from a JSON string
am_i_cited_prompt_bulk_providers_request_instance = AmICitedPromptBulkProvidersRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkProvidersRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_providers_request_dict = am_i_cited_prompt_bulk_providers_request_instance.to_dict()
# create an instance of AmICitedPromptBulkProvidersRequest from a dict
am_i_cited_prompt_bulk_providers_request_from_dict = AmICitedPromptBulkProvidersRequest.from_dict(am_i_cited_prompt_bulk_providers_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


