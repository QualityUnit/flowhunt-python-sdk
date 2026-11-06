# AmICitedInverseGapPromptsResponse

A page of prompts linked to one exact cited URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedInverseGapPromptResponse]**](AmICitedInverseGapPromptResponse.md) |  | [optional] 
**next_offset** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_inverse_gap_prompts_response import AmICitedInverseGapPromptsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInverseGapPromptsResponse from a JSON string
am_i_cited_inverse_gap_prompts_response_instance = AmICitedInverseGapPromptsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInverseGapPromptsResponse.to_json())

# convert the object into a dict
am_i_cited_inverse_gap_prompts_response_dict = am_i_cited_inverse_gap_prompts_response_instance.to_dict()
# create an instance of AmICitedInverseGapPromptsResponse from a dict
am_i_cited_inverse_gap_prompts_response_from_dict = AmICitedInverseGapPromptsResponse.from_dict(am_i_cited_inverse_gap_prompts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


