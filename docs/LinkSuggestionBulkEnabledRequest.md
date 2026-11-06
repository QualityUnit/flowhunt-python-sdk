# LinkSuggestionBulkEnabledRequest

Suggestion ids and the on/off switch to set on all of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_ids** | **List[str]** |  | [optional] 
**filter** | [**LinkSuggestionBulkFilter**](LinkSuggestionBulkFilter.md) |  | [optional] 
**enabled** | **bool** |  | 

## Example

```python
from flowhunt.models.link_suggestion_bulk_enabled_request import LinkSuggestionBulkEnabledRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkSuggestionBulkEnabledRequest from a JSON string
link_suggestion_bulk_enabled_request_instance = LinkSuggestionBulkEnabledRequest.from_json(json)
# print the JSON string representation of the object
print(LinkSuggestionBulkEnabledRequest.to_json())

# convert the object into a dict
link_suggestion_bulk_enabled_request_dict = link_suggestion_bulk_enabled_request_instance.to_dict()
# create an instance of LinkSuggestionBulkEnabledRequest from a dict
link_suggestion_bulk_enabled_request_from_dict = LinkSuggestionBulkEnabledRequest.from_dict(link_suggestion_bulk_enabled_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


