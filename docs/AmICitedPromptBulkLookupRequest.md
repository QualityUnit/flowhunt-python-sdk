# AmICitedPromptBulkLookupRequest

Request body asking which of a page of texts the domain already tracks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**contents** | **List[str]** | Prompt texts to look up | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_lookup_request import AmICitedPromptBulkLookupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkLookupRequest from a JSON string
am_i_cited_prompt_bulk_lookup_request_instance = AmICitedPromptBulkLookupRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkLookupRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_lookup_request_dict = am_i_cited_prompt_bulk_lookup_request_instance.to_dict()
# create an instance of AmICitedPromptBulkLookupRequest from a dict
am_i_cited_prompt_bulk_lookup_request_from_dict = AmICitedPromptBulkLookupRequest.from_dict(am_i_cited_prompt_bulk_lookup_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


