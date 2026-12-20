# AmICitedPromptGenerateRequest

Request body to generate AmICited prompt suggestions from a URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Homepage URL to analyze | 
**brand_name** | **str** | Optional brand name hint | [optional] 
**max_suggestions** | **int** | How many prompts to generate | [optional] [default to 5]
**include_preview** | **bool** | Generate a sample answer | [optional] [default to True]
**country** | **str** | ISO alpha-2 tracking country the prompts will be asked from; omit to write them in the homepage&#39;s language | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompt_generate_request import AmICitedPromptGenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptGenerateRequest from a JSON string
am_i_cited_prompt_generate_request_instance = AmICitedPromptGenerateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptGenerateRequest.to_json())

# convert the object into a dict
am_i_cited_prompt_generate_request_dict = am_i_cited_prompt_generate_request_instance.to_dict()
# create an instance of AmICitedPromptGenerateRequest from a dict
am_i_cited_prompt_generate_request_from_dict = AmICitedPromptGenerateRequest.from_dict(am_i_cited_prompt_generate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


