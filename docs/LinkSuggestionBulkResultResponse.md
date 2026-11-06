# LinkSuggestionBulkResultResponse

How many suggestions a mass toggle from the suggestions table changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 

## Example

```python
from flowhunt.models.link_suggestion_bulk_result_response import LinkSuggestionBulkResultResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkSuggestionBulkResultResponse from a JSON string
link_suggestion_bulk_result_response_instance = LinkSuggestionBulkResultResponse.from_json(json)
# print the JSON string representation of the object
print(LinkSuggestionBulkResultResponse.to_json())

# convert the object into a dict
link_suggestion_bulk_result_response_dict = link_suggestion_bulk_result_response_instance.to_dict()
# create an instance of LinkSuggestionBulkResultResponse from a dict
link_suggestion_bulk_result_response_from_dict = LinkSuggestionBulkResultResponse.from_dict(link_suggestion_bulk_result_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


