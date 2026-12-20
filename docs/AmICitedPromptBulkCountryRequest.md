# AmICitedPromptBulkCountryRequest

Request body to move many AmICited prompts to another tracking country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**prompt_ids** | **List[str]** | Prompt IDs to move | 
**country** | **str** | ISO alpha-2 target tracking country | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_country_request import AmICitedPromptBulkCountryRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkCountryRequest from a JSON string
am_i_cited_prompt_bulk_country_request_instance = AmICitedPromptBulkCountryRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkCountryRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_country_request_dict = am_i_cited_prompt_bulk_country_request_instance.to_dict()
# create an instance of AmICitedPromptBulkCountryRequest from a dict
am_i_cited_prompt_bulk_country_request_from_dict = AmICitedPromptBulkCountryRequest.from_dict(am_i_cited_prompt_bulk_country_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


