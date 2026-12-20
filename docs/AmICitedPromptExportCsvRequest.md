# AmICitedPromptExportCsvRequest

Request body to start an async CSV export of a domain's tracked prompts.  The optional filters mirror the dashboard's Tracked Prompts view so the export contains exactly the rows the user is looking at (no filter = the whole domain, capped server-side). ``search`` is bounded like the list route to keep the DB ``ILIKE`` cheap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**tag_id** | **str** | Any of 1–100 comma-separated tag UUIDs. | [optional] 
**country** | **str** | Optional ISO alpha-2 tracking-country filter | [optional] 
**search** | **str** | Case-insensitive substring match on prompt text | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_export_csv_request import AmICitedPromptExportCsvRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptExportCsvRequest from a JSON string
am_i_cited_prompt_export_csv_request_instance = AmICitedPromptExportCsvRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptExportCsvRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_export_csv_request_dict = am_i_cited_prompt_export_csv_request_instance.to_dict()
# create an instance of AmICitedPromptExportCsvRequest from a dict
am_i_cited_prompt_export_csv_request_from_dict = AmICitedPromptExportCsvRequest.from_dict(am_i_cited_prompt_export_csv_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


