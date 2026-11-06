# AmICitedPromptCreateRequest

Request body to create a single AmICited prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**content** | **str** | Prompt text | 
**tag_id** | **str** | Optional tag ID | [optional] 
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] 
**semantic_map_enabled** | **bool** |  | [optional] [default to False]
**country** | **str** | ISO alpha-2 tracking country | [optional] [default to 'US']
**providers** | **List[str]** | Optional scraper-provider allow-list (slugs). Omit (or null) to run against every currently enabled provider; an empty list is invalid. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_create_request import AmICitedPromptCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptCreateRequest from a JSON string
am_i_cited_prompt_create_request_instance = AmICitedPromptCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptCreateRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_create_request_dict = am_i_cited_prompt_create_request_instance.to_dict()
# create an instance of AmICitedPromptCreateRequest from a dict
am_i_cited_prompt_create_request_from_dict = AmICitedPromptCreateRequest.from_dict(am_i_cited_prompt_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


