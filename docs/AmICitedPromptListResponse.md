# AmICitedPromptListResponse

Response payload for a paginated list of AmICited prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedPromptResponse]**](AmICitedPromptResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_list_response import AmICitedPromptListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptListResponse from a JSON string
am_i_cited_prompt_list_response_instance = AmICitedPromptListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptListResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_list_response_dict = am_i_cited_prompt_list_response_instance.to_dict()
# create an instance of AmICitedPromptListResponse from a dict
am_i_cited_prompt_list_response_from_dict = AmICitedPromptListResponse.from_dict(am_i_cited_prompt_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


