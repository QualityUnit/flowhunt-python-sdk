# AmICitedPromptBrand

A brand AI answers named on one prompt in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**domain** | **str** |  | [optional] 
**mentions** | **int** |  | 
**share** | **float** |  | 
**best_position** | **int** |  | [optional] 
**is_you** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_prompt_brand import AmICitedPromptBrand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptBrand from a JSON string
am_i_cited_prompt_brand_instance = AmICitedPromptBrand.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptBrand.to_json())

# convert the object into a dict
am_i_cited_prompt_brand_dict = am_i_cited_prompt_brand_instance.to_dict()
# create an instance of AmICitedPromptBrand from a dict
am_i_cited_prompt_brand_from_dict = AmICitedPromptBrand.from_dict(am_i_cited_prompt_brand_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


