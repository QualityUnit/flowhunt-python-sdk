# AmICitedPromptBulkResultResponse

Response payload for a bulk prompt mutation (delete / tag).  ``count`` is the number of prompts actually affected — ids that did not exist under the workspace + domain are ignored and not counted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_bulk_result_response import AmICitedPromptBulkResultResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBulkResultResponse from a JSON string
am_i_cited_prompt_bulk_result_response_instance = AmICitedPromptBulkResultResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBulkResultResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_bulk_result_response_dict = am_i_cited_prompt_bulk_result_response_instance.to_dict()
# create an instance of AmICitedPromptBulkResultResponse from a dict
am_i_cited_prompt_bulk_result_response_from_dict = AmICitedPromptBulkResultResponse.from_dict(am_i_cited_prompt_bulk_result_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


