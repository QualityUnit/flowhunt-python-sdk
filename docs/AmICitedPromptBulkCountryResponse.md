# AmICitedPromptBulkCountryResponse

Result of a bulk country change: moved count and prompts left in place because the same prompt already exists in the target country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**skipped_prompt_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_country_response import AmICitedPromptBulkCountryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkCountryResponse from a JSON string
am_i_cited_prompt_bulk_country_response_instance = AmICitedPromptBulkCountryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkCountryResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_country_response_dict = am_i_cited_prompt_bulk_country_response_instance.to_dict()
# create an instance of AmICitedPromptBulkCountryResponse from a dict
am_i_cited_prompt_bulk_country_response_from_dict = AmICitedPromptBulkCountryResponse.from_dict(am_i_cited_prompt_bulk_country_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


