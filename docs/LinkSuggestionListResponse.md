# LinkSuggestionListResponse

One page of suggestions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**List[AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema]**](AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md) |  | [optional] 
**total** | **int** |  | [optional] [default to 0]
**page** | **int** |  | [optional] [default to 1]
**page_size** | **int** |  | [optional] [default to 50]

## Example

```python
from flowhunt.models.link_suggestion_list_response import LinkSuggestionListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkSuggestionListResponse from a JSON string
link_suggestion_list_response_instance = LinkSuggestionListResponse.from_json(json)
# print the JSON string representation of the object
print(LinkSuggestionListResponse.to_json())

# convert the object into a dict
link_suggestion_list_response_dict = link_suggestion_list_response_instance.to_dict()
# create an instance of LinkSuggestionListResponse from a dict
link_suggestion_list_response_from_dict = LinkSuggestionListResponse.from_dict(link_suggestion_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


