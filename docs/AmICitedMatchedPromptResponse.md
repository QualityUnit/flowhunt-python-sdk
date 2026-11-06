# AmICitedMatchedPromptResponse

One tracked prompt this query was matched to, and how.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**content** | **str** |  | 
**match_type** | **str** |  | 
**similarity** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_matched_prompt_response import AmICitedMatchedPromptResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMatchedPromptResponse from a JSON string
am_i_cited_matched_prompt_response_instance = AmICitedMatchedPromptResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMatchedPromptResponse.to_json())

# convert the object into a dict
am_i_cited_matched_prompt_response_dict = am_i_cited_matched_prompt_response_instance.to_dict()
# create an instance of AmICitedMatchedPromptResponse from a dict
am_i_cited_matched_prompt_response_from_dict = AmICitedMatchedPromptResponse.from_dict(am_i_cited_matched_prompt_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


