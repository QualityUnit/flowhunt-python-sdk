# PromptOwnerResponse

The page proposed (or pinned) as the owner of a tracked prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_url** | **str** |  | [optional] 
**similarity** | **float** |  | [optional] 
**is_override** | **bool** |  | [optional] [default to False]
**computed_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.prompt_owner_response import PromptOwnerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PromptOwnerResponse from a JSON string
prompt_owner_response_instance = PromptOwnerResponse.from_json(json)
# print the JSON string representation of the object
print(PromptOwnerResponse.to_json())

# convert the object into a dict
prompt_owner_response_dict = prompt_owner_response_instance.to_dict()
# create an instance of PromptOwnerResponse from a dict
prompt_owner_response_from_dict = PromptOwnerResponse.from_dict(prompt_owner_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


