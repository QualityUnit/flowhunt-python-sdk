# AmICitedInverseGapPromptResponse

One tracked prompt whose AI answer cited the selected URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**content** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_inverse_gap_prompt_response import AmICitedInverseGapPromptResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInverseGapPromptResponse from a JSON string
am_i_cited_inverse_gap_prompt_response_instance = AmICitedInverseGapPromptResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInverseGapPromptResponse.to_json())

# convert the object into a dict
am_i_cited_inverse_gap_prompt_response_dict = am_i_cited_inverse_gap_prompt_response_instance.to_dict()
# create an instance of AmICitedInverseGapPromptResponse from a dict
am_i_cited_inverse_gap_prompt_response_from_dict = AmICitedInverseGapPromptResponse.from_dict(am_i_cited_inverse_gap_prompt_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


