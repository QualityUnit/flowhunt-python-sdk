# AmICitedPromptDetailBrand

A brand mentioned within a single engine response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**position** | **int** |  | [optional] 
**is_you** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_brand import AmICitedPromptDetailBrand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailBrand from a JSON string
am_i_cited_prompt_detail_brand_instance = AmICitedPromptDetailBrand.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailBrand.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_brand_dict = am_i_cited_prompt_detail_brand_instance.to_dict()
# create an instance of AmICitedPromptDetailBrand from a dict
am_i_cited_prompt_detail_brand_from_dict = AmICitedPromptDetailBrand.from_dict(am_i_cited_prompt_detail_brand_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


