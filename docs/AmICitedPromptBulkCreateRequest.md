# AmICitedPromptBulkCreateRequest

Request body to create multiple AmICited prompts at once.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**contents** | **List[str]** | Prompt texts | 
**tag_id** | **str** | Optional tag ID | [optional] 
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] 
**semantic_map_enabled** | **bool** |  | [optional] [default to False]
**priority** | **bool** | Use DataForSEO&#39;s high-priority queue (results in ~5 min instead of ~45, billed double per result page). Newly created prompts on active domains are dispatched immediately; omit this for the standard provider queue. | [optional] [default to False]
**country** | **str** | ISO alpha-2 tracking country | [optional] [default to 'US']
**providers** | **List[str]** | Optional scraper-provider allow-list applied to every created prompt. Omit (or null) to run against every currently enabled provider; an empty list is invalid. | [optional] 
**update_duplicates** | **bool** | Also apply schedule, providers, tag and semantic map to prompts that already exist with the same text and country. | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_create_request import AmICitedPromptBulkCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkCreateRequest from a JSON string
am_i_cited_prompt_bulk_create_request_instance = AmICitedPromptBulkCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkCreateRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_create_request_dict = am_i_cited_prompt_bulk_create_request_instance.to_dict()
# create an instance of AmICitedPromptBulkCreateRequest from a dict
am_i_cited_prompt_bulk_create_request_from_dict = AmICitedPromptBulkCreateRequest.from_dict(am_i_cited_prompt_bulk_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


